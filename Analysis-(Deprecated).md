## Description
For the school subject Advanced Tools I am researching the difference between Physics settings in Unity.
On this wiki page the following Topics will be handled.
The hardware on which this was tested and the method of Testing, The Results of the Tests and the Conclusion.

**The evaluation proposal:** _“Objects that rotate will be having a higher impact on the FPS of the application over objects that do not rotate because of the more extensive physics calculations.”_
**Expectations:** I mainly Expect to learn more in depth about how the Physics work in Unity Engine, I expect that a higher poly model will perform worse than a lower poly model and that in the rotating items there's is a 0.5 times margin compared to the static object.

### The Hardware
All these tests were done on a laptop with two open programs Unity and Windows Defender.
[Hardware: ASUS TUF gaming laptop - A15 FA507NU-LP045W](https://tweakers.net/pricewatch/1911900/asus-tuf-gaming-a15-fa507nu-lp045w.html)

## The Tests
12 tests were conducted, for the Low and High-poly models A static and Rotating test was conducted. Every test started at 100 objects and increased to 1.000 objects to end at 10.000 objects.
The Suzanne Model was used which is a default mesh that comes loaded in with Blender3d.
To achieve the High-poly model the mesh was Smoothened and then Subdivided a minimum of three times.

## LowPoly
### Static
![LowPolyStatic100](https://github.com/Zaftan/AdvancedTools/assets/63283934/0de51628-8aae-430c-8389-78e7a38089be)
![LowPolyStatic1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/fea2632c-f048-46ad-84f3-6727e792cef5)
![LowPolyStatic10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/cd9016ed-078e-473b-9ba3-39236a8de32c)
In the pictures above you can see the test results of spawning and dropping Static Low-poly Suzanne models, the average frame was processed between the 0.001 and 0.003 seconds, in the worst case the result was 333.3333 Frames per Second.
The exception on this was when spawning in 10.000 objects, as visible in the chart there is a moment where every frame takes 0.008 seconds to be processed. This is 2.6 times as slow as before and decreases the result in this moment to 125 Frames per Second. after this it becomes and stays consistent again.

Mini Conclusion: In both worst case scenarios the Frames per Second of this scenario is higher than can be perceived by the human eye and therefore it works, this test shows that on the moment of impact the application struggles with processing the information this shows that even though it can be handled the scenario of doing all these calculations in one batch should be avoided and it should preferably be split into multiple batches.

### Rotation
![LowPolyRotating100](https://github.com/Zaftan/AdvancedTools/assets/63283934/ade67576-5f9e-4c31-a3b4-a33f6135af24)
![LowPolyRotating1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/047c5ddb-0f46-4b7b-91d9-77acbbd3b97a)
![LowPolyRotating10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/02d46b2b-c13b-48af-bff6-0ad18ff26351)
Surprisingly the results of a static test versus a test with rotation aren't too different until the thousand mark has been passed, however the results get worse the longer it goes on. With 10.000 objects the total Frames per Second drops to 14.28 this is significantly lower than the 60 Frames per Second the Eye can see and is therefore rules out as a workable result

## HighPoly
### Static
![HighPolyStatic100](https://github.com/Zaftan/AdvancedTools/assets/63283934/ae8a0b7a-d0bd-4d69-9df0-f2f3b09f516d)
![HighPolyStatic1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/84f462cf-6097-4c0d-97a7-be18db4c8421)
![HighPolyStatic10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/f597fb99-b2e1-4701-a472-12af2b0c409b)
This test starts at 0.004 and ends on 0.04 with 10.000 objects, this alone is already a drop of at least ten times between a hundred and ten thousand objects, and goes from 250 Frames per Second to 25 Frames per Second. This result is better than Low Poly models with Rotation.

Mini Conclusion: In the tested scenarios less items are always better, but also the results are surprisingly lower compared to the aforementioned expectations, in the Low-poly scenario the difference between rotating and non-rotating items was around the ~0.5 margin as expected. Seeing how the High-poly version already fall's off in a static scenario makes my new hypothesis: the performance of falling physics objects is dependent on the time and contact points it shares with the "ground" object. This is visible in the Lowpoly ten thousand items scenario where after touching the ground on the 7.5 second mark there is a spike in performance from which the trend stays the difference is that after this spike in performance the object are touching the ground. This can be proven in the next test where we add rotation to the Highpoly objects.

### Rotation
![HighPolyRotating100](https://github.com/Zaftan/AdvancedTools/assets/63283934/a8eea790-09ce-429b-aecd-c4235124f176)
![HighPolyRotating1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/79732f26-d981-4b67-bd14-95e6c0827fbb)
![HighPolyRotating10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/2cf237b4-2c68-409e-8a62-26c3bcc90ae6)
Against the previous expectations hundred items hitting the floor while rotating seems to be faster and happen around the 2.5 second mark. After this it takes some time until the frames per second are decreasing but they never peak about the 0.004 Second per Frame. With a thousand objects there is no frame drop and the frames per second stays in the thousand, using a thousand objects has a result 25 Frames per Second which is a more linear curve but a performance that is noticeable by the Human Eye. With ten thousand objects after contact it goes from 25 Frames per Second to 10 which is not usable.

# Conclusion
In this tested my hypothesis that rotating objects have a higher impact on the Frames per Second of an Application from which I expected that the difference wouldn't be over the 0.5 times different. This turned out to be wrong and scales per Object and Polygon amount. 
For a future test I will continue on this premise and I will try out different Impact Techniques and look into Batching objects together to see if it makes a difference.