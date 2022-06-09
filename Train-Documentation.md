# Classes
## Checkpoint
* The callback to save the latest checkpoint for each epoch
- Properties:
	- last_epoch: An `int` of the last epoch index
	- loss_fn: An optional `Loss` object
	- metrics: An optional `dict` with name in `str` and value of the `Metric` objects for metrics
	- model: Any type of model to be saved
	- optimizer: A `torch.nn.Optimizer` to be saved
	- save_weights_only: A `bool` flag of if only save state_dict of model
- Methods
	- Constructor
	        - Parameters:
		        - model: A target `torch.nn.Module`
		        - epoch: An `int` of epoch index
		        - optimizer: An optional `torch.optim.Optimizer` to be recorded
		        - loss_fn: An optional `torch.nn.Module` for loss function to be recorded
		        - metrics: An optional `dict` of the metrics with key in `str` and value in `torch.nn.Module` to be recorded
        - `from_saved`
	        - Load checkpoint from a saved checkpoint file
	        - Parameters:
		        - ckpt_path: A `str` of file path
		        - model: An optional `torch.nn.Module` to be loaded
        - `save`
	        - Saves current checkpoint
	        - Parameters:
		        - epoch: The `int` index of current epoch to save
		        - ckpt_path: The `str` of checkpoint path to save
## LrScheduleFreq
* The frequency enum of learning rate schedule

# Methods
* `initial_step_lr_scheduler`
	* Initialize learning rate scheduler for the initial epochs before training starts
	- Parameters:
		- lr_scheduler: The given lr scheduler in `torch.optim.lr_scheduler._LRScheduler`
		- initial_epoch: An `int` of the intial epoch index
- `update_lr`
	- Update lr scheduler and returns the current learning rate as a summary
		- Parameters:
		    - lr_scheduler: A `torch.optim.lr_scheduler._LRScheduler` to update
		- Returns: A `dict` of lr summary