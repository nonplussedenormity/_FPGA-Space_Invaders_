# _FPGA-Space_Invaders_
My notes and additions for our Space Invaders game built on an FPGA.

## About the Project

Space Invaders is a single-player shooting game written in Verilog for the Basys 3 FPGA board. It was my team's final project for Digital Logic and Design in 2023. The player moves a spaceship left and right to shoot waves of incoming enemies, with four lives and a score counter.

The complete project is in the original collaborative repository: [aa08453/FPGA-Space_Invaders](https://github.com/aa08453/FPGA-Space_Invaders). A [video of the game](https://youtu.be/2K7r7UfxI6Q) is also available.

I wrote these notes for junior students who want to know how a drawing becomes something displayed by an FPGA. My main work on the project was taking graphics drawn in MS Paint and turning them into the sprites and pictures shown in the game.

## How the graphics got into the FPGA

Getting a drawing into the FPGA took two or three tools chained together.

1. The graphics were drawn in Microsoft Paint on Windows.
2. The image (JPEG or PNG) was opened in GIMP and converted to an indexed colour palette, with clear boundaries between colours.
3. Another tool converted the pixel and colour information into hexadecimal values, a format that Verilog reads easily.
4. The hexadecimal values were saved as .mem files and loaded into Verilog memory.
5. Whenever a graphic was needed on screen, the design read it from that memory and displayed it.

For an example, see the [heart sprite](assets/heart.png) and its memory file, [Heart.mem](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/Heart.mem), in the original repository.

## From MS Paint to the Screen

```text
Drawing in MS Paint
    |
    v
Image .mem file             Palette .mem file
one index per pixel         red, green, blue for each index
    |                                |
    v                                |
ROM module ($readmemh)               |
    |                                |
    v                                |
Sprite module decides where to draw  |
    |                                |
    +----------------+---------------+
                     |
                     v
Top.v looks up the color and sends it to VGA
```

### 1. Draw the graphics

I started by drawing the graphics in MS Paint. The FPGA cannot simply open an image file during the game, so each drawing has to be represented as numbers.

The original repository contains the resulting memory files, but not the original MS Paint drawings or the script used to convert them. The rest of this section describes what can be followed in the files that are there.

### 2. Store pixel indices and a color palette separately

Each image is stored as a `.mem` file containing hexadecimal values. Instead of storing a full color for every pixel, the image stores an index. A second `.mem` file stores the colors for those indices.

For example, [new/Heart.mem](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/Heart.mem) contains mostly `00` and `01`, and [new/Heart_pal.mem](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/Heart_pal.mem) contains:

```text
00 00 00 ed 1c 24
```

Reading the palette three bytes at a time:

| Index | Red | Green | Blue | Color |
| --- | --- | --- | --- | --- |
| `00` | `00` | `00` | `00` | Black |
| `01` | `ed` | `1c` | `24` | Red |

![Heart sprite reconstructed from Heart.mem and Heart_pal.mem](assets/heart.png)

*The 20 × 20 heart, reconstructed and enlarged for this guide from `Heart.mem` and `Heart_pal.mem`.*

Storing an 8-bit index instead of 24-bit color uses one third of the memory. For a 20 × 20 image, that is 400 pixels.

### 3. Load the image into a ROM

Each ROM module declares an array and loads the image when the design is initialized. [new/LiveRom.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/LiveRom.v) does this for the heart:

```verilog
(*ROM_STYLE="block"*) reg [7:0] livememory_array [0:400];
initial begin
    $readmemh("Heart.mem", livememory_array);
end

always @ (posedge i_clk2)
    o_livedata <= livememory_array[i_liveaddr];
```

`$readmemh` reads hexadecimal values. The `ROM_STYLE="block"` attribute requests block memory on the FPGA. The same approach is used for larger pictures: [new/RealStartScreenRom.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/RealStartScreenRom.v) loads a start screen whose comments give its size as 300 × 161 pixels.

### 4. Decide where the sprite appears

[new/vga640x480.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/vga640x480.v) divides the board's 100 MHz clock down to a 25 MHz pixel clock and generates the timing for a 640 × 480 display. It outputs the current `x` and `y` position and a signal indicating whether that position is in the visible area.

A sprite module compares the current position with the sprite's boundaries. In [new/LivesSprite.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/LivesSprite.v), three heart indicators are placed at the top right. When the display reaches a heart, the module resets its memory address, then increments the address as the display moves across the heart. The number of remaining lives determines which hearts are shown.

### 5. Convert the index back into color

[new/Top.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/Top.v) loads each image's palette and chooses which active sprite to display at the current pixel. For the rocket:

```verilog
RED   <= (rocketpalette[(dout*3)])>>4;
GREEN <= (rocketpalette[(dout*3)+1])>>4;
BLUE  <= (rocketpalette[(dout*3)+2])>>4;
```

Multiplying the index by 3 finds the start of that color in the palette, because each color has three bytes. Shifting right by 4 keeps the upper four bits, because the Basys 3 VGA output uses four bits for each of red, green, and blue.

## Where to Look in the Original Repository

| Part | Example files |
| --- | --- |
| Display timing | [new/vga640x480.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/vga640x480.v) |
| Rocket | [new/RocketSprite.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/RocketSprite.v), [new/RocketRom.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/RocketRom.v) |
| Aliens and their movement | [new/AlienSprites2.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/AlienSprites2.v), [new/AlienMovement.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/AlienMovement.v) |
| Bullets | [new/BulletSprite.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/BulletSprite.v) |
| Lives and score | [new/LivesSprite.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/LivesSprite.v), [new/ZeroRom.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/ZeroRom.v) |
| Start and end screens | [new/StartSprite.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/StartSprite.v), [new/EndSprite.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/EndSprite.v) |
| Combining colors for output | [new/Top.v](https://github.com/aa08453/FPGA-Space_Invaders/blob/main/new/Top.v) |

The `new/` folder also contains earlier and unused versions of some files.

## What Was Difficult

As noted in the project report, displaying the rocket, aliens, score, and lives from memory files caused several problems. Some images appeared distorted. Each image used its own palette, and the display problems became much easier to resolve once that was understood.

## Suggestions If You Try This

- Use a small number of colors when drawing, and keep the background the same color across sprites.
- Resize the image to its final display size before converting it, and check that the number of values equals width × height.
- Name each image and its palette as a matching pair, and confirm which palette the top module loads.
- Test one small sprite on the display before adding the rest of the graphics.
- Keep the original drawings and the conversion script with the Verilog files so that a change to a drawing can be repeated easily.

## Future Work

This guide could be extended by adding the original drawings and a conversion script that takes an image and produces both `.mem` files. A single shared palette would also simplify the top-level module, although it would limit the colors available to each image.
