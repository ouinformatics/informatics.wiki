Task Queue
==========

The task queue is a way to call arbitrary takss running on worker nodes.

The task queue has a few requirements:
* RabbitMQ - for running the AMQP messages for actuall task execution
* MongDB - For storing task results
* Python and CherryPy - For running web interface for task submissions




