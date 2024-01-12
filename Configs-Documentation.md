# Classes 
#torchmanager/configs

## Configs
Basic Configurations
* extends: `argparse.Namespace`
* Abstract class

- Properties:
        - experiment: The name in `str` of the experiment
        - replace_experiment: A `bool` flag of if replace the old experiment folder if exists

- Method to implement:
        - show_settings: Printout current configurations, `torchmanager_core.view.logger` is recommended.