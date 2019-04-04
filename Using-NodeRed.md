### When your IBM account is set up, you can start using NodeRed

* Go to the NodeRed portal and you will see an example of a project
* You  can delete most of the projecy but you will need to keep the blue **IBM IoT App In**
  * After this node, you will need to add another **function** node.
  In this node you can define what payload will get trough the output of the **IoT** node
  <br>
  Example, If we want to pass on the data of the motion sensor:

  ``` javascript
   return {payload:msg.payload.data.motion};
  ```

  * Now we can monitor the output of the motion sensor, you can add text, add gauges and charts and other stuff. 
  <br>
  Our model looks something like this:
  <br>
  <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/nodeRed.png" alt="NodeRed" width="600">

### Adding a frontend to NodeRed
* This is just personal preference and it is something to play around with.
<br>
Our frontend looks like this:
 <img src="https://github.com/Kwinnieprince/pink_flamingo/blob/master/pictures/nodeRedFrontend.png" alt="NodeRed Frontend">
