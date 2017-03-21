_initiated by esteve:_

> What is this?
> -------------

> This is a set of projects (bindings, code generator, examples and more) that enables developers to write ROS2
> applications for the JVM and Android.

> Is this Java only?
> ------------------

> No, any language that targets the JVM can be used to write ROS2 applications.

> Including Android?
> ------------------

> Yep! Make sure to use [this fork](https://github.com/eProsima/Fast-RTPS/pull/26) as your DDS vendor.

This is a variation of implementation with same pattern than rosjava (ROS1) to facilitate migration.
with:
* bug fixed (generator msg)
* enable JNI cache (generator msg)
* packages
* ROS2 launcher