package org.firstinspires.ftc.teamcode.auton;

import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.OpMode;

import com.pedropathing.follower.Follower;
import com.pedropathing.pathgen.BezierCurve;
import com.pedropathing.pathgen.BezierLine;
import com.pedropathing.pathgen.PathChain;
import com.pedropathing.localization.Pose;

import org.firstinspires.ftc.teamcode.constants.Constants;

@Autonomous(name = "Decode 4-Config Auto", group = "A")
public class DecodeFourAuto extends OpMode {


  public enum StartConfig {
        LEFT_NEAR,
        LEFT_FAR,
        RIGHT_NEAR,
        RIGHT_FAR
    }

    // Pick which auton to run — you can change this manually or set up gamepad selection
private StartConfig config = StartConfig.LEFT_NEAR;  // TODO: change for your match

    // Pedro path follower
private Follower follower;

    // Starting pose for current config
private Pose startPose;

    // Paths for current auton
private PathChain path1;
private PathChain path2;

    // Simple state machine
private int pathState = 0;

    @Override
public void init() {
      telemetry.addLine("Initializing...");
      telemetry.update();

  follower = Constants.createFollower(hardwareMap);

  
  switch (config) {
      case LEFT_NEAR:
            startPose = new Pose(
                    10, 10, Math.toRadians(90)
         ); // TODO: REPLACE with real field coordinates
            break;

  case LEFT_FAR:
      startPose = new Pose(
                    10, 120, Math.toRadians(90)
        ); // TODO: REPLACE with real field coordinates
           break;

  case RIGHT_NEAR:
      startPose = new Pose(
                    120, 10, Math.toRadians(270)
        ); // TODO: REPLACE with real field coordinates
           break;

  case RIGHT_FAR:
      startPose = new Pose(
                    120, 120, Math.toRadians(270)
       ); // TODO: REPLACE with real field coordinates
           break;
  }

  follower.setStartingPose(startPose);

  
  buildPaths();

  telemetry.addLine("Ready!");
  telemetry.addData("Auton Selected", config);
  telemetry.update();
  }

    
private void buildPaths() {

  // Example points — YOU MUST CHANGE these for Decode field layout
Pose scoreZone = new Pose(60, 60, Math.toRadians(0));     // TODO
Pose pickupZone = new Pose(30, 90, Math.toRadians(180)); // TODO

      
 path1 = follower.pathBuilder()
      .addPath(new BezierLine(
                startPose,
                scoreZone
          ))
      .setLinearHeadingInterpolation(
                startPose.getHeading(),
                scoreZone.getHeading()
          )
       .build();

     
path2 = follower.pathBuilder()
      .addPath(new BezierCurve(
                        scoreZone,
                        new Pose(45, 70, 0),  // midpoint curve control — TODO
                        pickupZone
                ))
                .setConstantHeadingInterpolation(pickupZone.getHeading())
                .build();
    }


@Override
    public void start() {
        pathState = 0;
        telemetry.addLine("Auton Started!");
        telemetry.update();
    }

 @Override
    public void loop() {
        follower.update();

  switch (pathState) {

   case 0:
   follower.followPath(path1);
    pathState = 1;
   break;

 case 1:
   if (!follower.isBusy()) {
 // TODO: drop pixel / score here
      pathState = 2;
    }
  break;

  case 2:
  follower.followPath(path2);
  pathState = 3;
  break;

  case 3:
  if (!follower.isBusy()) {
  // TODO: pickup / park
  pathState = -1;  // finished
  }
   break;
  }

  telemetry.addData("Auton Config", config);
  telemetry.addData("Current X", follower.getPose().getX());     telemetry.addData("Current Y", follower.getPose().getY());
  telemetry.addData("Heading", follower.getPose().getHeading());
  telemetry.addData("Path State", pathState);
  telemetry.update();
  }
}
