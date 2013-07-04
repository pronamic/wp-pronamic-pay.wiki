To register a new Wizard you are required to pass an instance of 
`Pronamic_WordPress_ConfigurationWizard_Wizard`
into the 
`Pronamic_WordPress_ConfigurationWizard_Factory::register_wizard();`  method.

### Register Wizard
To ensure that you are not causing unnecessary overhead. There is a preferred hook to register and create your wizards.

To register a new wizard, hook into the action 'register_wizard'. 

`
add_action( 'register_wizard', 'prefix_register_wizard' );
` 