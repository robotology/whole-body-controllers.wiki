In order to avoid duplicating documentation, please refer to this list of **OFFICIAL** documentation:

#### WBC installation and usage:

- follow the repository [README](https://github.com/robotology/whole-body-controllers#installation-and-usage)

#### How to run simulations and experiments

- [How-to-run-controllers-with-gazebo-simulator](https://github.com/robotology/whole-body-controllers/blob/master/doc/How-to-run-controllers-with-gazebo-simulator.md)
- [How-to-run-controllers-on-real-iCub](https://github.com/robotology/whole-body-controllers/blob/master/doc/How-to-run-controllers-on-real-iCub.md)
- [How-to-setup-iCub-for-wbc-experiments](https://github.com/robotology/whole-body-controllers/blob/master/doc/How-to-setup-iCub-for-wbc-experiments.md)
- [static GUI instructions](https://github.com/robotology/whole-body-controllers#static-gui-for-simulink)

#### Specific controllers description:

- [fixed-base-joints-torque-control](https://github.com/robotology/whole-body-controllers/tree/master/controllers/fixed-base-joints-torque-control/README.md)
- [floating-base-balancing-position-control](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-position-control/README.md)
- [floating-base-balancing-torque-control](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/README.md)
- [floating-base-jerk-control](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-jerk-control/README.md)
- [simulink-balancing-simulator](https://github.com/robotology/whole-body-controllers/blob/master/controllers/simulink-balancing-simulator/README.md)

#### Troubleshooting (installation issues):

- issue detailing better the ways to add the required paths to Matlab:
     * https://github.com/robotology/whole-body-controllers/issues/68

#### Troubleshooting (Matlab issues):

- refer to the [WBToolbox troubleshooting documentation](https://robotology.github.io/wb-toolbox/mkdocs/troubleshooting/)
- issues documenting specific Matlab bugs: 
     * https://github.com/robotology/whole-body-controllers/issues/65
     * https://github.com/robotology/whole-body-controllers/issues/59 
     * https://github.com/robotology/whole-body-controllers/issues/67
     * https://github.com/robotology/whole-body-controllers/issues/93

#### Troubleshooting (control issues):

- in case of a failure of the `Yoga` demo, here are the list of parameters that may help to fix it. Try to modify the value of these parameters:
  * **high frequency vibrations**: lower the [CoM](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/app/robots/iCubGenova04/gainsAndReferences.m#L21) and/or [joints](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/app/robots/iCubGenova04/gainsAndReferences.m#L43) gains;
  * **failure while switching contacts**: edit the [CoM delta](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/app/robots/iCubGenova04/gainsAndReferences.m#L97)
  * **robot not switching**: change the [On/Off contact forces threshold](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/app/robots/iCubGenova04/configStateMachine.m#L39).