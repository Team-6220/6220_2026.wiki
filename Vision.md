# Vision Resources
This year we're using [Limelight Lib](https://docs.limelightvision.io/docs/docs-limelight/apis/limelight-lib) as our vision processing library. 

During season we used "relative aiming" -- our way of calling "turning the robot according to the raw camera input of where the april tag is relative to the robot and where we want that tag be in our camera". It doesn't work if the camera doesn't see a tag and if it sees multiple it might get confused.

We used megatag 1, we call "global aiming", for targeting for off season. Megatag 1 retrieves more info than just the raw "camera-relative" april-tag info. It draws on the camera-to-bot pose information and a given pose for the tag it's staring at to figure out where the robot is on the field and pass it into the `poseEstimator` in Swerve.java. This allows us to aim even if we don't see a tag directly as it uses.