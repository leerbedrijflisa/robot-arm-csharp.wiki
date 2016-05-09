Iteration 1
-----------
* Any time the server responds with a message that is not following our protocol, we throw a `ProtocolException`.
* `robotArm.Speed` influences the time it takes for the server to respond. Still, we don't scale `robotArm.Timeout` with the speed, because the client has no way of knowing whether the speed is distributed linearly.
* None of the methods are async, even though they probably will use async calls internally. We might add async variants of the methods later.
* For the colors, we use an enum instead of strings, because that's more idiomatic, i.e. more C#-y.
* We considered clamping the speed, but in the end decided not to because we don't know how we would clamp NaN. We now throw an `ArgumentOutOfRangeException`.
* The controllers are called `RobotArmController` and `AsyncRobotArmController`, because the namespace is already called `RobotArm`. A namespace and a class aren't allowed to have the same name.
* The `timeout` is a float, because seconds worked better for the Python library, instead of milliseconds.