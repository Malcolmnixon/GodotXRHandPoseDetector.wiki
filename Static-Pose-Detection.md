# Overview 
This page describes an approach to detecting hand poses.

# Finger Position Terminology
The following are standard finger posing terms and how to detect them.

## Finger Flexion
Finger Flexion is bending of a finger at the proximal joint. As such it can be measured by detecting the angle from the metacarpal to the proximal joint as measured in the direction of closing the hand into a fist.

### Finger Flexion of 0 degrees
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/0a4bbde8-c349-421c-a41b-c98c460adca1)
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/d67e235e-da49-4f61-803b-7448cba98796)

### Finger Flexion of 90 degrees
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/f873c1fe-44db-4d91-968b-f63f603bbbcc)
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/122812b8-6a41-4894-b0bc-40d7aecf758c)

## Finger Curl
Finger Curl is the bending of the finger at the intermediate and distal joints. As such it can be measured by detecting the angle from the proximal to the distal joint as measured in the direction of closing the hand into a fist.

### Finger Curl of 0 degrees
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/16955884-42bc-4c5b-b583-799801dfd4a9)
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/be248ea1-d1cc-4e1e-b2a7-8e0f478815a9)

### Finger Curl of 180 degrees
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/5834af56-8c11-4385-bd91-887381771daa)
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/cf0b7a80-054b-44d0-8782-cbfd63d450b2)

## Finger Abduction
Finger Abduction is the separation of fingers at the proximal joint. As such it can be measured by detecting the angle between the two selected fingers at the proximal joint as measured orthogonal to the direction of closing the hand into a fist.

### Index to Middle Abduction of 0 degrees
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/ce8f3ea8-ba09-4831-ac85-55fba0f25308)
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/6485215a-b549-40b0-af5f-a37a1b6345e0)

### Index to Middle Abduction of 30 degrees
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/2704ff53-f32e-4141-967c-e37951aefa1e)
![image](https://github.com/Malcolmnixon/GodotXRHandPoseDetector/assets/1863707/36fe4588-6c5e-4794-94e2-f4a7913fe389)


