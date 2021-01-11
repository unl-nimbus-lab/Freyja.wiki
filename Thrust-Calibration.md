Few autopilots actually have an interface that allows `thrust` as a direct input (in Newtons). For generic AscTec and Pixhawk builds, one has to scale the thrust to fall within a suitable (normalised) range. Freyja uses a single unitless launch argument, `thrust_scaler`, to control this.

Do this one-time setup to determine the value of `thrust_scaler` for your vehicle with its battery type.

## Basic Outline
0. Start with setting the correct `total_mass`, and set `thrust_scaler` to 200 (default). Set `bias_compensation` to "off".
1. Set target altitude (`pd`) to a known and safe value (say -0.75m).
2. Pick a fresh battery, and fly in computer mode.
3. Adjust `thrust_scaler` in steps of about 20 until close enough:   
   * decrease if the vehicle settles below the target altitude
   * increase if the vehicle hovers above the target altitude.

> **Recommended/Typical values**   
>   * 3-cell LiPo, standard DJI Flamewheel build := 100   
>   * 4-cell LiPo, standard DJI Flamewheel build := 200
>   * 3-cell LiPo, standard AscTec Hummingbird   := 20