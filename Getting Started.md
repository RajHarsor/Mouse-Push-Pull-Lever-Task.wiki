## General Layout of Behavioral Paradigm

Regardless of the specific task, the general layout of the behavioral paradigm is as follows:

<div style="text-align:center;">

```mermaid
stateDiagram-v2
    direction LR
    state "Mouse holds lever in rest position for x ms" as S
    state "Cue Onset" as C
    state "Mouse moves lever to certain position" as M
    state "Mouse gets reward or punishment" as R
    state "Intertrial Interval" as I
    S --> C
    C --> M
    M --> R
    R --> I
    I --> S
```
</div>

Specifics will vary depending on the task, but the general layout will remain the same. The specifics will be broken down according to the paradigm in following sections.

## Building the Structure

### Parts List

The structure of the behavior box is built mainly using ThorLabs parts along with some other items. The parts are listed below:

| Part Name                                                                                                                                                                                                                                                       | Part Number | Supplier      | Link                                                                 | Quantity |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|---------------|----------------------------------------------------------------------|----------|
| MB612F - Aluminum Breadboard, 6" x 12" x 1/2", 1/4"-20 Taps                                                                                                                                                                                                     | MB612F      | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=MB612F           | 1        |
| RA90 - Right-Angle Clamp for Ø1/2" Posts, 3/16" Hex                                                                                                                                                                                                             | RA90        | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=RA90             | 7        |
| BA1S - Mounting Base, 1" x 2.3" x 3/8"                                                                                                                                                                                                                          | BA1S        | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=BA1S             | 2        |
| PH2 - Ø1/2" Post Holder, Spring-Loaded Hex-Locking Thumbscrew, L = 2"                                                                                                                                                                                           | PH2         | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=PH2#ad-image-0   | 2        |
| PH1.5 - Ø1/2" Post Holder, Spring-Loaded Hex-Locking Thumbscrew, L = 1.5"                                                                                                                                                                                       | PH1.5       | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=PH1.5#ad-image-0 | 1        |
| PH3 - Ø1/2" Post Holder, Spring-Loaded Hex-Locking Thumbscrew, L = 3"                                                                                                                                                                                           | PH3         | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=PH3#ad-image-0   | 1        |
| PH1 - Ø1/2" Post Holder, Spring-Loaded Hex-Locking Thumbscrew, L = 1"                                                                                                                                                                                           | PH1         | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=PH1#ad-image-0   | 5        |
| BE1 - Ø1.25" Studded Pedestal Base Adapter, 1/4"-20 Thread                                                                                                                                                                                                      | BE1         | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=BE1#ad-image-0   | 1        |
| CF038-P5 - Clamping Fork, 0.40" Counterbored Slot, Universal, 5 Pack (Only sold in 5-packs)                                                                                                                                                                     | CF038       | ThorLabs      | https://www.thorlabs.com/thorproduct.cfm?partnumber=CF038-P5         |          |
| Various Assortment of Posts Sorry for not being specific - a lot of post sizes can be substituted for others, therefore  it might be best to see whats available, see if works and buy as necessary                                                             |             | ThorLabs      | https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=1266       | 1        |
| Aluminum Male-Female Hex Thread Adapter 1/4"-20 to M5 X 0.8 mm Thread Size                                                                                                                                                                                      | 91646A216   | McMaster-Carr |                                                                      | 1        |
| TK84857337T Arm Only Arm Type Articulating Base Height 7.4 mm Base Size 7.4 mm H Base Type Non-Magnetic Compatible Indicator Mounts 6 mm Fine Adjustment Position Fine Adjust Top FAT Holding Power 0 lbf Maximum Reach 178 mm Working Length of Post/Lower Arm | 91646A216   | Grainger      |                                                                      | 1        |
| DIYMAG Powerful Neodymium Bar Magnets,Heavy Duty Magnets with Double-Sided Adhesive,Rare Earth Magnet Perfect for Fridge,DIY,Garage,Kitchen, Science,Craft,Office-60x10x3mm,10 Pack                                                                             | B07WCBDPMJ  | Amazon        |                                                                      | 2        |
| Serological Pipette                                                                                                                                                                                                                                             |             |               | Stole this from Masayouri's Lab                                      | 1        |

Please also note that sizes, quantities may vary and certain parts can be switched out for other parts.

Additionally, you will need screws and a ThorLabs screwdriver to put the structure together. The specific screws are not listed here.

#### Additional Structural Parts for Visual Cortex Task

For the Visual Cortex Task, the following parts are also needed (in addition to the parts listed above):

- Additional BE1s (ThorLab Pedestal Base Adapter)
- An Additional PH2
- Additional CF038 bases
- Additional Posts (Various sizes)

### Actually Building

Truthfully, the best way to build the structure of a box is to look at an example. No picture I put on here will likely do it justice for all the angles and sides a picture can capture.

If you're trying to build a visual cortex + sound cue evoked task box, a good example would be Box "Bonn-6" in the lab. If you're trying to build a sound cue evoked task box, a good example would be Box "Rio-5" in the lab. Please note that all visual task boxes are also sound cue evoked task boxes, so you can look at any visual cortex box for an example.

## Building the Circuit

Building the circuit for the behavioral paradigm is likely the first step someone wants to do when making a new box. It's time consuming and requires a lot of attention to detail, but it's not difficult. The circuit is built on a breadboard and is composed of a few main components:

## Uploading the Arduino Code