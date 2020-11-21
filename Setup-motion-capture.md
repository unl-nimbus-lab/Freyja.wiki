Motion capture systems (such as Vicon, OptiTrack etc) that have ROS interfaces are supported by Freyja's `state_manager`. For typical setups, all you need to do is to pass a launch argument with the right topic name. A default ENU convention is assumed for the motion-capture data.


### Pre-checks
- Verify that topic updates locally on a terminal:
  - Check topic updates on (`rostopic echo -c <topic>`).
  - Ensure high rate using (`rostopic hz <topic>`).
  
  Usual rates are ~200Hz, but lower rates are ok assuming the filter length is not too large. Filters are "sample domain", so a 21-element filter would lag too much for a 50Hz topic.

- Verify that `/current_state` updates correctly:
  - `/current_state/state_vector[0]` and `/current_state/state_vector[0]` are the North and East components.
  - `/current_state/state_vector[8]` is Yaw, and has a left-handed chirality (should be 0 when facing North, +90 when East..).
  
  **Note:** within an indoor-space, "north" is something you can arbitrarily define - does not have to be true north, as long as east is to the right. For Vicon (with the `vicon_bridge` ROS interface), the default ENU convention would mean that Vicon's `+Y == N`, `+X == E`, `+Z == -D`, and `yaw=0` when vehicle faces Vicon's `+Y`.