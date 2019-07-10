In this article you will learn how to control zigbee devices with ZigBeeNet.

We have almost all [ZigBeeClusters](https://github.com/zigbeenet/ZigbeeNet/tree/master/libraries/ZigBeeNet/ZCL/Clusters) implemented by generating code with the [autocode generator](https://github.com/zigbeenet/ZigbeeNet/tree/master/autocode/ZigBeeNet.CodeGenerator) and a [cluster definition file](https://github.com/zigbeenet/ZigbeeNet/blob/master/autocode/ZigBeeNet.CodeGenerator/Resources/zcl_definition.md) which is based on the [official documents](https://github.com/zigbeenet/ZigbeeNet/blob/master/docs/zigbee-protocol/Zigbee-cluster-library-specification.pdf)

You can use them to control your devices as you like or need.

You need to get the node and endpoint adress for sending a command to a node. 
Here an article how to do this: [Get node and endpoint addess](https://github.com/zigbeenet/ZigbeeNet/wiki/Get-node-and-endpoint-address)

Here is an example to turn a light on or off and set brightness level

```cs
// Get endpoint address
var endpointAddress = endpoint.GetEndpointAddress();

// Create a command object
OnCommand onCmd = new OnCommand();

// Send command via network manager
await networkManager.Send(endpointAddress, onCmd);

// Create a command object with parameters
var command = new MoveToLevelWithOnOffCommand()
{
    // Level from 0 to 255, where 255 = 100 %
    Level = byte.Parse(level),
    // Time for changing (smoothly overflow)
    TransitionTime = ushort.Parse(time)
};

await networkManager.Send(endpointAddress, command);
```

For a better overview just take a look at the [official documents](https://github.com/zigbeenet/ZigbeeNet/blob/master/docs/zigbee-protocol/Zigbee-cluster-library-specification.pdf) or our [cluster definition file](https://github.com/zigbeenet/ZigbeeNet/blob/master/autocode/ZigBeeNet.CodeGenerator/Resources/zcl_definition.md) which is used for code generation. There will be all valid parameters, values, scales etc.