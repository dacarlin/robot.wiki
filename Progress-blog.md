# Open-source liquid handling robots for laboratory automation 

After taking a couple of months to pause and consider the challenges I've faced building liquid handling robots, I decided to write down a few thoughts. 

## The initial idea 

Laboratory automation is potentially hugely useful. In a recent publication ([Carlin 2015](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0147596)), we used Transcriptic, a cloud laboratory platform, to transform the throughput of a student project by an order of magnitude. However, we still have a long way to go in building robots that can automate tasks in our own labs. What we need is a robot that can be helpful to a graduate student or postdoc, one that is cheap, reliable, and easily programmable. 

Most commercial lab robots are designed to take a single experiment and do it a gajillion times, not be good at more than one thing. And they're certainly not meant to be programmed for prototyping new experiments. They're also precious little walled gardens in two ways: the desire to keep them proprietary prevents you from programming them for new features, and they're physically boxed to make repairs, modifications, and upgrades difficult or impossible. They're also expensive, which keeps their use to big labs and pharma who actually want to do the same experiment a gajillion times, and out of the hands of small labs that want to use them to design cool experiments. 

### The big win is in reproducibility 

When I first started playing around with robots, I was doing it since I'm lazy and I don't like to do too much pipetting and I thought that a lab robot would help me do "high-throughout" enzyme assays like you might do in a big lab or pharm. However, as I've learned more about how lab automation fits in, I've realized that the big win is for small labs, and it's not in speed or throughout. Those are nice and you get those for free with lab automation. The big win for small labs, and for science, is in reproducibility. 

Lab automation at the level where you can write instructions in Python and have a small modular set of robots perform the tasks is so much easier to share than a manual protocol. There can never be parity between two researchers half a world apart doing the same experiments, but cheap programmable lab robots encourage protocols that can be shared and results that can be combined and compared, even within one lab across time (and graduate students). Of course, sharing robotic protocols only works when you have a robot, and in that case, somebody needs to design a robot that is as modular and programmable as a team of undergraduate students. So why hasn't anybody done it yet?

## Timeline 

An early idea was the modification of existing Cartesian gantry machines to the task of liquid handling. [Russell Neches](http://vort.org) came up with the idea of adding a pipet effector to a 3D printer to combine the tasks of 3D printing and liquid handling. At the same time, I became interested in building a stand-alone liquid handler from scratch and writing about the experience. 

### Off the shelf? 

We purchased a collection of off-the-shelf and custom 3D printed parts from OpenTrons, who promised a fully-functional liquid handling robot for $2000. We should have known better, because the jumble of shitty 3D-printed parts that arrived alongside standard components in, literally, ZipLock bags after we had paid for the robot was an absolute joke. 

After a few weeks of trying to put their design together, I decided I could do better. 

### Router-style design 

I stripped down their robot to the ShapeOKO frame that it was based on and got something like smooth linear motion with the TinyG controller board. It was also at this time when Russell and I were collaborating on a design for the pipet effector. I threw away the dinky OpenTrons idea to use an actual human hand pipettor bolted to the Z axis and Russell and I designed our own.  

The first thing I had to learn was how to use the various controller chips available. After playing with the Raspberry Pi (no onboard stepper motor controllers) and the Arduino UNO (too few controllers), I stepped up to the $200 boards.

### The pipet effector 

After a few days of playing around with the CNC mill in the Genome Center, we had a milled aluminum design that turned out to be dud. I turned back to my Makerbot printer and, using Russell's idea of using 1 mL tuberculin syringes, had a working pipet effector hooked up to the robot in about a week. At this point, I sent Russell and excited cell phone video of the robot in action.

### Software control reveals problems in linear motion 

It was also around this time when I wrote the first version of the Python API to translate Transcriptic's `autoprotocol` language to GCODE that could be understood by the controller board. 

While testing the ShapeOKO-style bot's ability to pipet to and from wells in a standard 96-well plate, I found inconsistencies in the linear motion. Specifically, the X axis was stretched compared to the Y axis. After weeks of fiddling with belt tension, software compensation, and various V wheels, I gave up on the ShapeOKO machine style. After being hit in the face a few times by a swiftly-moving robot arm, I reasoned that its powerful cutting force was actually undesirable in the context of liquid handling. I wanted to try to build a softer bot. 

### Softer bot: the cantilever design 

After taking a few weeks to think about the previous iterations, I set out to develop a completely custom design based on off-the-shelf boltable parts, and a few carefully-designed 3D printed parts. I chose to use 3D printed parts only where I couldn't find an off-the-shelf part. 

The result was the best design yet, the cantilever bot shown in the photos below. This design ultimately fell victim to the same problems with the ShapeOKO design: inaccuracies in linear motion. 

### Linear motion woodshed 

After taking apart the cantilever bot, I decided to go back to first principles and design various single-axis linear motion systems and test them for accuracy and speed. 

+ lead-screw motion with V wheel cart on MakerSlide
+ dual-motor belt-based motion with V wheel cart on MakerSlide
+ single-motor belt-based motion with V wheel cart on V rail 