
WildCamera will be the first wildlife camera able to carry out simple neural network inference on the camera itself.

The electrical power, compute power and RAM available will all be limited and so only simple neural network inference will be carried out on the camera itself - with neural network inference by deeper neural networks which require much more electrical power, much more compute power and much more fast RAM being done later on more powerful machines.

A rough estimate of what is possible using the Neural-ART Accelerator on the ST STM32N6x7 MPU is given in this article:

_"For example, when running the Ultralytics YOLOv8n model at **256 by 256** resolution on the STM32N6, the system reached **34 frames per second** with each inference taking about 29 milliseconds. Power measurements showed it used only **9.4 millijoules per inference**, making it well-suited for real-time vision tasks on low-power devices."_ (Will's emphasis.)

https://www.ultralytics.com/customers/embedded-vision-ai-with-ultralytics-yolo-and-stmicroelectronics-mcu

Texas Instruments TI AM67A MPU on the BeagleY-AI - a c. 4 TOPS NPU (TI call it an MMA)
NXP i.MX 8M Plus - a c. 2 to 3 TOPS NPU
ST STM32MP25 - a 1.35 TOPS NPU

Neural-ART Accelerator is a trademark of ST.