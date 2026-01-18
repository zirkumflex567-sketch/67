# Arena Settings Snapshot

Source scene: Assets/Scenes/Arena.unity
Date: 2026-01-16

## Vehicle
GameObject: Vehicle
- Transform (world): position ~ (28.0, 30.0, -7.0)  
- Rigidbody: mass 800, linearDamping 0.5, angularDamping 1.0, useGravity true, interpolate Interpolate, collisionDetection Continuous Dynamic
- ThirdPersonVehicleController:
  - maxSpeed 18
  - boostMultiplier 1.6
  - acceleration 55
  - deceleration 70
  - turnSpeed 120
  - snapToGround true
  - groundCheckHeight 8
  - groundOffset 0.2
  - groundSnapSpeed 20
  - alignToGround true
  - groundAlignSpeed 8
  - groundedTolerance 0.2
  - autoGroundOffset true
  - autoOffsetPadding 0.02
  - useGravity true
  - gravity 28
  - maxFallSpeed 40

## Camera
GameObject: Vehicle/VehicleCameraRig
- VehicleCameraOrbit:
  - yawSpeed 60
  - pitchSpeed 45
  - minPitch -10
  - maxPitch 35
  - recenterSpeed 3
  - zoomSpeed 12
  - minDistance 2
  - maxDistance 100
  - lookAtTarget Vehicle/VehicleCameraRig

GameObject: CinemachineCamera
- CinemachineThirdPersonFollow:
  - Damping (0.2, 0.6, 0.4)
  - ShoulderOffset (0, 1.2, 0)
  - VerticalArmLength 2
  - CameraDistance 7.5

## Enemy Spawning
GameObject: EnemySpawner
- EnemySpawner:
  - autoSpawn true
  - spawnInterval 2.5
  - maxAlive 69
  - initialSpawn 6
  - spawnRadius 40
  - groundCheckHeight 10

## Game Settings (code defaults)
- GameSettings.CameraRotationSensitivity default: 0.4
