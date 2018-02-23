# Project Scope
Development of computer vision system specifically to detect lane markings only. Obstacles, including cars and pedestrians, will be ignored for the sake of simplicity. Demo will probably be static given the time frame ( e.g. will use prerecorded driving footage from a front grill perspective and demonstrate detection of lane markings and mock steering output to correct deviations from the center of the lane)

# Milestones:
1. Get program to recognize lane marking and lane position from mp4 video on a desktop machine.
    1. Scenarios – I’m thinking we don’t tackle all of these before moving onto the PID, etc. Can come back to implement more.
        1. Straight single lane roadways or no-passing two lane roads (solid yellow left lane marking and solid white right lane marking)
        1. Passing permitted two lane roads (broken yellow left lane marking and solid white right lane marking) 
        1. Curving single lane roadways or no-passing two lane roads (solid yellow left lane marking and solid white right lane marking) [MAYBE] more important when it comes to obstacle avoidance
    1. Definition of done
        1. Correctly identify both left lane marking and right lane marking more than 97% of time
        1. Should not loose either marking for more than 2 seconds at a time when marking is present. Harder for broken markings, need curve fitting
    1. Timeline
        1. 4-5 person months
1. PID control output (left, right) based upon recognition should keep vehicle in center of lane.
    1. Definition of done
        1. Vehicle control should stay within +/- 10% of centerline. Assuming vehicle is 7 feet wide and lane is 10 feet wide, this would keep the vehicle >= 6 inches away from the lane markings.
    1. Timeline
        1. 1 person month
1. Port program to embedded device.
    1. Definition of done
        1. Choose hardware that is able to gather video, process the video, and electrically output directional control
        1. Port application to embedded device
    1. Timeline
        1. 2-3 person months
1. (Stretch) Mount on RC

# Getting everything setup

[[Project ramp up|Project ramp up]]

[[How to use Git|Using Git]]

[[Issues with GitHub|Issues-with-GitHub]]

# Meeting Notes

* [[Sync-Up 2017-09-08|Sync-Up-2017-09-08]]
* [[Sync-Up 2017-09-15|Sync-Up-2017-09-15]]
* [[Sync-Up 2017-09-25|Sync-Up-2017-09-25]]
* [[Sync-Up 2017-09-29|Sync-Up-2017-09-29]]
* [[Sync-Up 2017-10-03|Sync-Up-2017-10-03]]
* [[Sync-Up 2017-10-06|Sync-Up-2017-10-06]]
* [[Sync-Up 2017-10-20|Sync-Up-2017-10-20]]
* [[Sync-Up 2017-10-27|Sync-Up-2017-10-27]]
* [[Sync-Up 2017-11-10|Sync-Up-2017-11-10]]
* [[Sync-Up 2017-11-17|Sync-Up-2017-11-17]]
* [[Discussion 2017-11-21|Discussion 2017-11-21]]
* [[Sync-Up 2017-12-01|Sync-Up-2017-12-01]]
* [[Sync-Up 2017-12-08|Sync-Up-2017-12-08]]
* [[Sync-Up 2017-12-20|Sync-Up-2017-12-20]]
* [[Sync-Up 2017-12-29|Sync-Up-2017-12-29]]
* [[Sync-Up 2017-01-05|Sync-Up-2017-01-05]]
* [[Sync-Up 2017-01-12|Sync-Up-2017-01-12]]
* [[Sync-Up 2017-01-19|Sync-Up-2017-01-19]]
* [[Sync-Up 2017-01-25|Sync-Up-2017-01-25]]
* [[Sync-Up 2017-02-12|Sync-Up-2017-02-12]]
* [[Sync-Up 2017-02-16|Sync-Up-2017-02-16]]
* [[Sync-Up 2017-02-23|Sync-Up-2017-02-23]]