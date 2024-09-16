## Implementation of the Kalman filter

The Kalman filter is an algorithm that provides an efficient computational means to estimate the state of a process in a way that minimizes the mean of the squared error. It is widely used in control systems, navigation, and time-series prediction due to its effectiveness in filtering out noise from measurements.

The Kalman filter assumes that the true state of the system is governed by a linear dynamic system model, which is described by:

- State Transition Model: This model predicts the next state of the system based on the current state.
- Measurement Model: This relates the state of the system to the measurements we observe.

The Kalman filter operates in two main steps:

- Prediction Step:
    - Predict the next state of the system.
    - Predict the error covariance, which gives an estimate of the uncertainty.
- Update Step:
    - Compute the Kalman Gain, which tells how much weight should be given to the new measurement versus the prediction.
    - Update the state estimate using the measurement.
    - Update the error covariance.

Since we must consider both speed and the change of the speed (acceleration, deceleration) we need a two dimensional Filter matrix two handle the two dimensional vector [v, dv/dt]. 

So the core of the Kalman filter class, that we implemented, is the member function

```
float KalmanFilter::update(float measurement)
{
    // Get the current time and calculate deltaTime
    auto currentTime = std::chrono::steady_clock::now();
    std::chrono::duration<float> elapsedSeconds = currentTime - lastUpdateTime;
    float deltaTime = elapsedSeconds.count();

    // Store the current time as the last update time
    lastUpdateTime = currentTime;

    // Prediction update (assuming a constant acceleration model)
    estimationErrorCovariance[0][0] += deltaTime * (2 * estimationErrorCovariance[1][0] + deltaTime * estimationErrorCovariance[1][1] + processNoiseCovariance[0][0]);
    estimationErrorCovariance[0][1] += deltaTime * estimationErrorCovariance[1][1];
    estimationErrorCovariance[1][0] += deltaTime * estimationErrorCovariance[1][1];
    estimationErrorCovariance[1][1] += processNoiseCovariance[1][1];

    // Measurement update
    float y = measurement - state[0]; // Innovation or measurement residual
    float S = estimationErrorCovariance[0][0] + measurementNoise; // Innovation covariance
    kalmanGain[0] = estimationErrorCovariance[0][0] / S;
    kalmanGain[1] = estimationErrorCovariance[1][0] / S;

    // Update state estimate
    state[0] += kalmanGain[0] * y;
    state[1] += kalmanGain[1] * y;

    // Update error covariance
    estimationErrorCovariance[0][0] -= kalmanGain[0] * estimationErrorCovariance[0][0];
    estimationErrorCovariance[0][1] -= kalmanGain[0] * estimationErrorCovariance[0][1];
    estimationErrorCovariance[1][0] -= kalmanGain[1] * estimationErrorCovariance[0][0];
    estimationErrorCovariance[1][1] -= kalmanGain[1] * estimationErrorCovariance[0][1];

    return state[0]; // Return the filtered speed
}
```

The Kalman filter is used between the reading of the CAN data and the conversion from rotations per minute to speed.