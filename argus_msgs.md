# Overview
argus_msgs contains the top-level message and service definitions used by many argus packages.

# Messages

## FiducialDetection
Describes an ordered set of 2D points that comprise a fiducial detection.

Used in: atags, fiducials

## FilterStepInfo
Details of a Kalman filter predict or update cycle. 

Used in fieldtrack, percepto

## FloatVectorStamped
A timestamped variable-length floating-point vector.

Used in broadcast

## ImageFiducialDetections
A timestamped group of FiducialDetections, generally from a single image.