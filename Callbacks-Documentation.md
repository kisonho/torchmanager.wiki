# Classes 
## Callback
* An empty basic training callback
* Methods
	* `on_batch_end`
		* The callback when batch ends

		- Parameters:
			- batch: An `int` of batch index
			- summary: A `dict` of summary with name in `str` and value in `float`
	* `on_batch_start`
		*  The callback when batch starts
	        - Parameters:
		        - batch: An `int` of batch index
	* `on_epoch_end`
		* The callback when batch ends
	        - Parameters:
		        - epoch: An `int` of epoch index
		        - summary: A `dict` of training summary with name in `str` and value in `float`
		        - val_summary: A `dict` of validation summary with name in `str` and value in `float`
	* `on_epoch_start`
		* The callback when epoch starts
		- Parameters:
			- epoch: An `int` of epoch index
	* `on_train_end`
		* The callback when training ends
* `on_train_start`
	* The callback when training starts
	* Parameters:
	        - initial_epoch: An `int` of initial epoch index

## LastCheckpoint
* The callback to save the last checkpoint during training
* extends: `Callback`
- Properties:
	- ckpt_path: A `str` of checkpoint path

## LrSchedueler
* The callback to step learning rate scheduler
* extends: `Callback`
- Parameters:
	- freq: An `_lr.LrScheduleFreq` of the frequency to update learning rate

## MonitorType
* The enum of monitor types

## BestCheckpoint
* The callback to save the latest checkpoint for each epoch
* extends: `LastCheckpoint`
- Properties:
        - best_score: A `float` of the best score to be monitored
        - monitor: A `str` of the summary name to be monitored
        - monitor_type: A `MonitorType` of the monitor

## TensorBoard
* The callback to record summary to tensorboard for each epoch
* extends: `Callback`
- Properties:
        - writer: A `tensorboard.SummaryWriter` to record scalars
* Methods:
	* `add_graph`
		* Add graph to TensorBoard
	
		- Parameters:
		        - model: A `torch.nn.Module` to add
		        - input_shape: An optional `tuple` of in `int` for the inputs
