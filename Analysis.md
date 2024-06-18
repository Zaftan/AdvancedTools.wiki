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
12 tests were conducted, for the Low and High-poly models A static and Rotating test was conducted where the object falls to the ground. Every test started at 100 objects and increased to 1.000 objects to end at 10.000 objects.
The Suzanne Model was used which is a default mesh that comes loaded in with Blender3d.
To achieve the High-poly model the mesh was Smoothened and then Subdivided a minimum of three times.
This was repeated another 12 times, but instead of the object falling to the ground it was falling inside a centrifuge where it after landing continued tumbling.

# Scenario 1 - Falling Objects
In this scenario the engine will be tested by letting objects fall to the ground from 100 units distance and measuring the impact it has on Unity

## LowPoly
### Static
![LowPolyStatic100](https://github.com/Zaftan/AdvancedTools/assets/63283934/3ed89786-e6eb-4a0a-b6b8-9b9265c9559f)
![LowPolyStatic1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/abeb5505-9504-44c6-8329-68d4f75dcadc)
![LowPolyStatic10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/82e0dde4-36ee-43a9-b6fd-e37af1119ba7)
As visible in the first picture the average frame time is less than 0.002 seconds and that there is a periodic spike to 0.004 seconds that is predictable and over a longer period there is a predictable spike to 0.008 seconds.
In the pictures that follow the amount of objects increase, in the first increase the average frame rate is higher for the first half of the test and in the second half it returns to the same time as in the first test. In the last test the average time went over the 0.01 seconds to complete a frame, but it smoothed out a tiny bit earlier before the second test.
This result was mostly predictable with the exception of the earlier smoothening on the last test

### Spinning
![LowPolySpin100](https://github.com/Zaftan/AdvancedTools/assets/63283934/078b045b-3784-4b41-af85-229a8ceda570)
![LowPolySpin1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/4c180751-d144-456a-bc5b-3009974d6d3b)
![LowPolySpin10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/7c768f20-ee82-467c-ab4a-62460f87c515)
In the first test that was conducted the trend of frame drops (visualized by spikes in the chart) appeared in the same consistency as in the static test that was done before. In the second test this was not the case, in the beginning it took less time to complete a frame where as in the later part it went up and stayed consistently higher. In the last test it is visible that it takes 0.03 seconds to complete a frame, and at the time of impact this number goes up drastically to 0.08 seconds to complete a frame. During this last test it was visible for the human eye that the engine was struggling where as before this was not as apparent.

## HighPoly
### Static
![HighPolyStatic100](https://github.com/Zaftan/AdvancedTools/assets/63283934/fa181f67-1f91-4695-9eef-8d743077d422)
![HighPolyStatic1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/91c359c3-78b9-4ff6-aa22-70fe0c5378bb)
![HighPolyStatic10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/91b043bb-dabc-40a7-be7d-974ac95b341d)
In the first image it is visible that the trend of the aforementioned frame drops appears clearly again, it always was there but it was less apparent before during this test you can see that the average framerate also is less consistent (visualised by the thicker line).
During the second test, the dataset had less entries because it took longer to complete frames, you can see this in the vertical axis and by the spacing in the trend line, although visible for the eye this test with more objects has a more consistent result, whereas normally the impact is highly noticeable in the graph here it is visualized by a smaller bump at the begging. The last test was the same as the second one and only differed on the fact that the average time it took to complete a frame was higher.

### Spinning
![HighPolySpin100](https://github.com/Zaftan/AdvancedTools/assets/63283934/e8f3fcd4-09d1-4156-878b-e65aeb9d0add)
![HighPolySpin1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/5a1275f6-a11b-487a-8153-ab1dcce969e8)
![HighPolySpin10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/02e55fd3-48e8-43c5-bfe9-ebcc00ca783d)
During the first and second test the results were similar to that of the previous ones, the difference for the last test was that there's 2 spikes in data before a huge climb the only observable difference was that the moment the first objects hit the ground there was a frame drop and after the first objects hit the ground the rest followed which was the rapid climb in seconds per frame.

# Conclusion from Scenario 1
This scenario was predictable, dropping items that are static are less intensive than spinning items. What I did not expect is that the high poly rotating would have 2 spikes before rapidly climbing in seconds per frame. My expectations are that the collision check is struggling with the spikes and therefore does not register the other objects and from the moment it notices the other objects it starts climbing.

# Scenario 2 - The Centrifuge
In this scenario the engine will be tested by letting objects fall into a centrifuge and keep tumbling them until the test is over.

## LowPoly
### Static
![LowPolyStatic100](https://github.com/Zaftan/AdvancedTools/assets/63283934/c3e697f4-9853-41ff-b37e-e9c2346e5fb3)
![LowPolyStatic1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/5e8789c7-e0f6-4311-a4f5-e7961ea8829b)
![LowPolyStatic10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/2033de85-2eef-491f-8f76-f26ccb51d2b9)
This test started off the same as the previous scenario minus the fact that instantly you can notice a wave, this wave is created by the tumbling of the objects in the last test this wave is the clearest due to the minimum time per frame going to 0.02 seconds when the centrifuge is colliding with the object and going down to 0.002 seconds when the object is not colliding, this can also be seen by the observer.

### Spinning
![LowPolySpin100](https://github.com/Zaftan/AdvancedTools/assets/63283934/e038c036-e040-4b70-a7ba-401c3c9ced46)
![LowPolySpin1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/a84545e4-d670-4608-b886-643b9109117e)
![LowPolySpin10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/a8b56513-f8a1-4c19-a197-4b65cae38685)
In this scenario the first test is almost identical to the previous one besides that it takes longer this can be justified by the fact that the objects spin. In the second test the base time is almost always 0.05 but it is consistent and for the last test you can see the dips in the chart where the objects are not hitting the centrifuge, this gap becomes bigger and bigger because objects start glitching through the centrifuge and start permanently colliding with the ground which causes more items to fall which ends up resulting in the big climb at the end of the test.

## HighPoly
### Static
![HighPolyStatic100](https://github.com/Zaftan/AdvancedTools/assets/63283934/592a96e1-c464-4d7e-85ee-00f9e218c64e)
![HighPolyStatic1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/58202d97-b7e7-4c62-836e-84e2a486b150)
![HighPolyStatic10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/4cd6ebb8-3e1f-438c-ae83-f98d9338e7a3)
This test has been the most consistent of all and there is not a lor of interesting to say about it besides that the seconds per frame is incredibly high on default and that this might be the cause of the consistent result.

### Spinning
![HighPolySpin100](https://github.com/Zaftan/AdvancedTools/assets/63283934/3df9d866-7927-44a7-a86f-ff8c331d0af3)
![HighPolySpin1000](https://github.com/Zaftan/AdvancedTools/assets/63283934/6a8dea00-cdca-4f3e-a476-5dcd5abe7ae2)
![HighPolySpin10000](https://github.com/Zaftan/AdvancedTools/assets/63283934/e434bd4a-e96d-48d2-9c35-580739cd29bd)
This test is similar to the tests done before and the last test is identical to the low poly version of the tumbler. All of these however have similar results in performance however the time does go up.

# Conclusion from Scenario 2
In Scenario 2 it was noticeable that the default time for the tests was a lot higher, this is quiet easily explainable because of the tumbler, it adds a chaos factor to the test which is unpredictable/hard to predict, an interesting thing that was noticed was that the patterns stay consistent across tests.

# Final conclusion
In total 24 tests were conducted inside of Unity (Version 2022.3.23f1) in this version it is noticeable that the results that were gotten are consistent and the only major change is the response time that scales between objects and quality of the object. The most interesting result was that in scenario 2 spinning objects had the same behaviour and that the only major difference was that the response time was higher. After noticing this I looked at the other tests and saw that it might not be (easily) visible, most test scenarios tended to repeat themselves. but would change in timing. My hypothesis that spinning objects would have a higher impact on the engine was correct but something that was learned from these tests is that even though it might have a different impact the patterns that were found in these tests were often consistend