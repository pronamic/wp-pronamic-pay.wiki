To register a new Wizard you are required to pass an instance of 
[Pronamic_WordPress_ConfigurationWizard_Wizard](https://github.com/pronamic/wp-pronamic-ideal/blob/feature/configurationWizard/classes/Pronamic/WordPress/ConfigurationWizard/Wizard.php)
into the 
[Pronamic_WordPress_ConfigurationWizard_Factory::register_wizard()](https://github.com/pronamic/wp-pronamic-ideal/blob/feature/configurationWizard/classes/Pronamic/WordPress/ConfigurationWizard/Factory.php#L7) method.

### Register Wizard
To ensure that you are not causing unnecessary overhead. There is a preferred hook to register and create your wizards.

To register a new wizard, hook into the action 'register_wizard'. 

```php
<?php

add_action( 'register_wizard', 'prefix_register_wizard' );
```

### Create Wizard
Inside your callback function from `register_wizard` action, you would do something similar to the following:

```php
<?php

$basic_wizard = new Pronamic_WordPress_ConfigurationWizard_Wizard( 'basic', 'Basic' );
```

The first parameter is a unique name for this wizard and should aim not to collide with names from other people.  It is used purely for internal processes and would not be seen by the user.

#### Add Step

Wizards have steps associated with them. These steps have the content and settings associated with them.

```php
<?php

$first_step = $basic_wizard->add_step( 'First Step' );
```

The only parameter into the above method is the title for that step. This will be used in the displaying of the wizard, so also please make this translatable.

The above method will return an instance of [Pronamic_WordPress_ConfiguationWizard_Step](https://github.com/pronamic/wp-pronamic-ideal/blob/feature/configurationWizard/classes/Pronamic/WordPress/ConfigurationWizard/Step.php) in which you will be adding the specific settings to.

#### Add Settings

The returned value from the `add_step()` method gives you access to 1 main new method, `add_setting`.  This method requires an instance of [Pronamic_WordPress_ConfigurationWizard_Field_Field](https://github.com/pronamic/wp-pronamic-ideal/blob/feature/configurationWizard/classes/Pronamic/WordPress/ConfigurationWizard/Field/Field.php).

[Pronamic_WordPress_ConfigurationWizard_Field_Field](https://github.com/pronamic/wp-pronamic-ideal/blob/feature/configurationWizard/classes/Pronamic/WordPress/ConfigurationWizard/Field/Field.php) is an abstract class in which other classes have extended.  The full list of current Fields with the Pronamic iDeal Plugin can be found here. [link]

To continue with an example, we will for now, just add a plain text field.

```php
<?php

$first_step->add_setting( new Pronamic_WordPress_ConfigurationWizard_Field_Text( 'First Field', 'first_field_setting' );
```

All Field classes that come with Pronamic iDeal require 2 parameters passed into the creation of the class. The first parameter is the label name. Used in the displaying of the actual input.  The second parameter is the option key you wish to save that setting to.

_Fields can save ANYWHERE if you write your own classes. Please see the 'Extend' page._

#### Final Step

Once you have added all the steps and settings you want. The final step is to register the wizard.

```php
<?php

Pronamic_WordPress_ConfigurationWizard_Factory::register_wizard( $basic_wizard );
```

Now the wizard will show up in the Wizard page under the iDeal menu button.