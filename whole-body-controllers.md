WBC does not have a wiki. Here is the list of **OFFICIAL** documentation:

#### Installation and usage:

- follow the [README](https://github.com/robotology/whole-body-controllers/blob/master/README.md)

#### Specific controllers description:

- [fixed-base-joints-control](controllers/fixed-base-joints-control/README.md)
- [floating-base-balancing-position-control](controllers/floating-base-balancing-position-control/README.md)
- [floating-base-balancing-torque-control](controllers/floating-base-balancing-torque-control/README.md)

#### How to run simulations and experiments

- [documentation folder](https://github.com/robotology/whole-body-controllers/tree/master/doc)
- [static GUI instructions](https://github.com/robotology/whole-body-controllers#static-gui-for-simulink)

#### Troubleshooting (Matlab issues):

- refer to the [WBToolbox troubleshooting documentation](https://robotology.github.io/wb-toolbox/mkdocs/troubleshooting/)
- issues documenting specific Matlab bugs: 
     * https://github.com/robotology/whole-body-controllers/issues/65
     * https://github.com/robotology/whole-body-controllers/issues/59 

#### Troubleshooting (control issues):

- in case of a failure of the `Yoga` demo, here are the list of parameters that may help to fix it. Try to modify the value of these parameters:
  * **high frequency vibrations**: lower the [CoM](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/app/robots/iCubGenova04/gainsAndReferences.m#L21) and/or [joints](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/app/robots/iCubGenova04/gainsAndReferences.m#L43) gains;
  * **failure while switching contacts**: edit the [CoM delta](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/app/robots/iCubGenova04/gainsAndReferences.m#L97)
  * **robot not switching**: change the [On/Off contact forces threshold](https://github.com/robotology/whole-body-controllers/blob/master/controllers/floating-base-balancing-torque-control/app/robots/iCubGenova04/configStateMachine.m#L39).