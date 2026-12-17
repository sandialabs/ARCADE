# C++ Module Example

Modules:

- zmq-srv - Opens a ZMQ server on port 5556. Can connect to either the ZMQ
  client, or the broker. The server receives messages and produces 2
  random values.
- zmq-client - Opens a ZMQ client that connects to zmq-srv. This is
  primarily used for testing/debugging
- shmem - Interfaces with the broker using shared memory. Can connect to ZMQ
  server isntead of Simulink to mimic the simple round-trip example

An installation of cppzmq is required to build the examples (`libzmq3-dev`
on Ubuntu systems). To compile:

```shell
ninja
```

In the following examples, all commands are run from the ARCADE/Connectors/Cpp
directory and assumes the broker has been compiled and resides in the
ARCADE/DataBroker/Unix directory.

## Simple client / server test

Open a terminal and run:

```shell
./zmq-srv
```
In a second shell run:

```shell
./zmq-client
```
You should see values updating in both shells.

## ZMQ server with DataBroker and Simulink

To run the simple Python example using the zmq-srv instead of the ZMQ
python script, ensure input.json is in co-sim mode and using Simulink as
the executable.

```json
{
    "Simulator": [
        {
            "executableName": "Simulink",
            "hold": "false",
            "co_sim_enable": "true"
        }
    ],
    "cosim": [
        {
            "sync_enable": "true",
            "outputs": "Output_Value_1,Output_Value_2"
        }
    ]
}
```

Next, follow the simple example to load the Simulink model. Instead of running
the Python program, execute the following from a shell in the Cpp directory:

```shell
./zmq-srv
```

Finally, start the Simulink simulation.  You should see the values update
the same way they updated in the Python example.

## ZMQ server with DataBroker and shmem

To run the simulation using the C++ shmem program instead of Simulink,
do the following:

In the Cpp directory, update input.json to use shmem instead of Simulink
as shown below.

```json
{
    "Simulator": [
        {
            "executableName": "./shmem",
            "hold": "false",
            "co_sim_enable": "true"
        }
    ],
    "cosim": [
        {
            "sync_enable": "true",
            "outputs": "Output_Value_1,Output_Value_2"
        }
    ]
}
```

Start the data broker using the following command:

```shell
../../DataBroker/Unix/DataBroker
```

The data broker should start and wait for an external connection. It should
have output similar to that shown below:

```shell
Endpoint Initialization Complete
***Enter X to stop simulation***
```

In a second shell, start the zmq-server using the following command:

```shell
./zmq-srv
```

You should then see the output of the zmq-srv window update with values.
