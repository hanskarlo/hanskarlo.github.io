+++
draft = false
title = 'About me'

showDate = false
showReadingTime = false
showTableOfContents = true
showAuthor = false
layout = 'simple'
+++

{{< figure
    src="deer.jpg"
    alt="Me with deer"
    caption="Nara Park 8/2024"
    default=true
    width=60%
>}}

# Hi :wave: I'm Hans!

{{< lead >}}
I'm an engineer focused on embedded systems, real time software, and hardware design.
{{< /lead >}}

I also specialize in turning vague requirements into working systems, and working relentlessly towards creative solutions to problems that *definitely did not happen in sim*.

When I'm not *bashing* my head against a terminal, you may find me in a D&D Campaign, a single player RPG, reading sci-fi/cosmic horror, or simply learning new things.

---

# :mortar_board: Academia

{{< figure
    src="Dice8th.jpg"
    style="inline"
    default=true
    caption="DICE 8th floor 9/17"
    width=70%
>}}


{{< lead >}}
I studied **electrical engineering** at the **University of Alberta** from **2017-2022**.
{{< /lead >}}



## AlbertaSat: A student-led cube satellite project
{{< figure
    src="AlbertaSat_logo.png"
    style="inline"
    default=true
    width=20%
>}}

{{< lead >}}
I was part of the **ADCS and Educational Outreach** teams at **AlbertaSat**.
{{< /lead >}}

This was my one and only foray into extracurriculars in uni, and it was perhaps the most fun, interesting, and rewarding experiences I've ever had.

{{< figure
    src="AlbertaSat_Cleanroom.jpg"
    style="inline"
    default=true
    caption="Anti-static *everything* was required when working with the 10x10cm ~$15000 space hardware."
    width=70%
>}}

{{< figure
    src="AlbertaSat_MagShield_Exp.jpg"
    style="inline"
    default=true
    caption="Ever wonder what a magnetic shield looked like?"
    width=70%
>}}

{{< lead >}}
**I led and coordinated** a **multi-disciplinary** effort in magnetic characterization testing of satellite ADCS and space-weather research hardware.
{{< /lead >}}

The multi-day magnetic characterization campaign was designed to answer questions across teams, including validating ADCS firmware and hardware interfaces, measuring system power consumption, and understanding how ADCS components affected space-weather instruments.

My role focused on facilitating collaboration between ADCS, space-weather research, systems teams, and university staff to design the test apparatus and supporting/writing firmware unit tests. This work required careful technical planning, as well as coordinating logistics and schedules months in advance to align teams, hardware, and test objectives.

<br>

{{< figure
    src="AlbertaSat_Outreach_Game.gif"
    style="inline"
    default=true
    caption="[Asteroid Dodger](https://scratch.mit.edu/projects/605478607)"
>}}

{{< lead >}}
One of my more underrated contributions was a game written in [scratch](https://scratch.mit.edu): **Asteroid Dodger**.
{{< /lead >}}

The team was brainstorming introductory coding lesson plans for those in Grades 5-9. These lessons were meant to be **fun, engaging, and motivating**, all while being **delivered remotely** during the **height of the COVID-19 pandemic**. Enter: **Asteroid Dodger**, a simple interactive game where players dodge incoming asteroids as the [AuroraSat](https://nwtresearch.com/research-projects/projects/sky-and-space/cubesat). 

The project was setup to guide students to complete the building blocks and puzzle pieces of the game, introducing them to basic coding concepts and logic, with the final, rewarding outcome being playing the game itself. You can check it out yourself [here](https://scratch.mit.edu/projects/605478607).

<br>


## Capstone project: IOTENSR, a sensor for SARS-CoV-2 bioaerosols

{{< figure
    src="Capstone_Cover.jpg"
    style="inline"
    default=true
    width=70%
>}}

{{< lead >}}
A device as a proxy-proxy-indicator for communicating COVID-19 risk in indoor spaces.
{{< /lead >}}

Indeed, the device itself is an environment sensor that captured CO<sub>2</sub> levels, which in turn was used as a proxy-indicator for COVID-19 risk indoors.

{{< figure
    src="Capstone_PCB.gif"
    style="inline"
    default=true
    width=70%
    caption="Custom device PCB concept featuring a glorious silkscreen portrait of our client on the back"
>}}

{{< figure
    src="posterWifi.png"
    style="inline"
    default=true
    width=70%
    caption="Custom smartphone app WiFi provisioning page"
>}}

{{< figure
    src="Capstone_ThingSpeak.jpg"
    style="inline"
    default=true
    width=70%
    caption="Mathworks' ThingSpeak was used as a dashboard for logging CO<sub>2</sub> levels"
>}}

The project was a group effort, where my contributions were mainly found in:
- a custom PCB designed in KiCAD
- a custom smartphone application designed in Flutter
- ESP32 firmware (ESP-IDF) leveraging FreeRTOS, using peripherals such as WiFi, BLE, I2C, and GPIO
- a custom WiFi provisioning feature facilitated by BLE across the device featuring a custom GATT profile and the smartphone app

See the work [here](https://github.com/EE-Team10-Capstone).


<br>


## Aro Robotics Systems
{{< figure
    src="Logo V3.png"
    style="inline"
    default=true
    width=20%
>}}

{{< lead >}}
I started my career at an industrial robotics startup in Edmonton: **Aro Robotics Systems**. 
{{< /lead >}}


{{< figure
    src="Aro_MM.jpeg"
    style="inline"
    default=true
    width=70%
>}}

In typical startup fashion, I solely led my projects end-to-end, assuming many roles and responsibilities which in sum included:
- Hardware/electronics design
- Firmware design for said hardware
- Software that interfaces with said hardware, and occasionally top-level features,

along with other physical minutiae that included hand-soldering and connector/cable/harness assemblies.


{{< figure
    src="Omni5_render.jpg"
    style="inline"
    default=true
    width=70%
>}}

{{< lead >}}
My work with the Omni5 was definitely the **most challenging**, but in turn the **most rewarding**: I solely led the complete end-to-end development of the Omni5 robotics software stack from the register level up to the application layer.
{{< /lead >}}

In sum (without giving too much away :wink:), the stack is composed of:

- **A master EtherCAT application**: interfaces with the 6 servo joints, managing their states, control modes, and data management leveraging a Xenomai kernel backend enabling reliable hard-real-time operation at 1kHz.
- **ROS2 integration**: A `ros2_control` hardware interface bridges the real-time data pipeline to ROS2 for enabling top level controllers and visual servoing.
- **MoveIt2 motion planning**: A motion planning feature-set and real-time visual servoing leveraging the MoveIt2 framework.


<br>


## :punch: Academia: Round 2

{{< figure
    src="meme.jpeg"
    style="inline"
    default=false
    caption="Guess which one I haven't done yet :)"
>}}

In May 2025, I started my MSc journey, where I am co-supervised by Drs Mahdi Tavakoli and Vivian Mushahwar as a part of the [Telerobotic and Biorobotic Systems Group](https://www.ece.ualberta.ca/~tbs/pmwiki/index.php), and the [Rehabilitation Engineering Lab](https://sites.ualberta.ca/~rehabeng/default.htm), respectively, where my research involves **smart assistive robotics for mobility and rehabilitation aid**.

<br>

{{<lead>}}
I hope to fill this section out with pictures I can reflect back on.
{{</lead>}}

---

# 🔧 Skills & Technologies

- **Embedded Systems:** STM32, ESP32, AVR
- **Real-Time Systems:** Xenomai, PREEMPT_RT, FreeRTOS
- **Robotics & Control:** ROS2, MoveIt2, Nav2, ros2_control, EtherCAT
- **Hardware Design:** PCB design (Altium, KiCAD, Eagle), 
- **Software Development:** Python, C, C++, Linux, Git, Make, CMake, Flutter, Hugo (for this site!)


---

# 📄 My Resume

{{< embed-pdf url="Hans_Jarales_Resume_Generic.pdf" >}}