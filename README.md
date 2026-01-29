# Renault Scenic IV windshield wipers' actuators [STM32G431KB]
The part numbers are [288A54125R](https://allegro.pl/listing?string=288A54125R) and [288157018R](https://allegro.pl/listing?string=288157018R). The left one (at least for the European version) communicates with the BCM (body control module) over the LIN bus [19200 bps], whereas the right one takes commands from the left one using standard UART communication (no break and sync fields, bitrate much higher than allowed by the LIN standard). Sniffing the bus between the drives is shown [here](https://github.com/ufnalski/uart_to_arduino_plotter_g431kb). Have fun with multi-drive systems! Two drives are better than one :wink:

![Renault Scenic IV wiper actuators in action](/Assets/Images/renault_scenic_wiper_actuators_in_action.jpg)
![Renault Scenic IV right wiper actuator OK](/Assets/Images/renault_scenic_right_wiper_actuator_ok.JPG)
![Renault Scenic IV right wiper actuator error](/Assets/Images/renault_scenic_right_wiper_actuator_error.JPG)
![Renault Scenic IV position of wiper actuators](/Assets/Images/renault_scenic_wiper_actuators_plot.JPG)

> [!IMPORTANT]
> At least three different wiper modes can be induced by turning the encoder knob (adjustable_byte). A full set of modes can be found [here](https://github.com/ufnalski/lin_bus_golf7_wiper_actuator_g474re) - I haven't reverse engineered them yet for Renault Scenic IV. I will probably leave it to you :innocent:

# Pinout

| Pin # | Left drive (master) | Right drive (slave) |
|:-----:|:-------------------:|:-------------------:|
| 1     | 12 V                | 12 V                |
| 2     | GND                 | GND                 |
| 3     | NC                  | NC                  |
| 4     | UART (64 kbps)      | UART (64 kbps)      |
| 5     | LIN bus (19200 bps) | NC                  |

# Missing files?
Don't worry :slightly_smiling_face: Just log in to MyST and hit Alt-K to generate /Drivers/CMCIS/ and /Drivers/STM32G4xx_HAL_Driver/ based on the .ioc file. After a couple of seconds your project will be ready for building.

# Call to action
Create your own [home laboratory/workshop/garage](http://ufnalski.edu.pl/control_engineering_for_hobbyists/2025_dzien_popularyzacji_matematyki/Dzien_Popularyzacji_Matematyki_2025.pdf)! Get inspired by [ControllersTech](https://www.youtube.com/@ControllersTech), [DroneBot Workshop](https://www.youtube.com/@Dronebotworkshop), [Andreas Spiess](https://www.youtube.com/@AndreasSpiess), [GreatScott!](https://www.youtube.com/@greatscottlab), [bitluni's lab](https://www.youtube.com/@bitluni), [ElectroBOOM](https://www.youtube.com/@ElectroBOOM), [Phil's Lab](https://www.youtube.com/@PhilsLab), [atomic14](https://www.youtube.com/@atomic14), [That Project](https://www.youtube.com/@ThatProject), [Paul McWhorter](https://www.youtube.com/@paulmcwhorter), [Max Imagination](https://www.youtube.com/@MaxImagination), [Nikodem Bartnik](https://www.youtube.com/@nikodembartnik), [Stuff Made Here](https://www.youtube.com/@StuffMadeHere), [Mario's Ideas](https://www.youtube.com/@marios_ideas), [Aaed Musa](https://www.aaedmusa.com/), [Haase Industries](https://www.youtube.com/@h1tec), and many other professional hobbyists sharing their awesome projects and tutorials! Shout-out/kudos to all of them! Promote [README-driven learning](http://ufnalski.edu.pl/proceedings/sene2025/Ufnalski_PE_formatted_SENE_2025.pdf) :sunglasses:

> [!WARNING]
> Automotive actuators - do try them at home :grey_exclamation:

220+ challenges to start from: [Control Engineering for Hobbyists at the Warsaw University of Technology](http://ufnalski.edu.pl/control_engineering_for_hobbyists/Control_Engineering_for_Hobbyists_list_of_challenges.pdf).

Stay tuned!
