## General setup

#### How do I set up the SDK on my device?
See the detailed [Step-by-Step guide](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c#build) to get started

#### How do I set up logging?  
KVS WebRTC C SDK offers 7 levels of verbosity.  
`1. LOG_LEVEL_VERBOSE=1`  
`2. LOG_LEVEL_DEBUG=2`   
`3. LOG_LEVEL_INFO=3`  
`4. LOG_LEVEL_WARN=4`  
`5. LOG_LEVEL_ERROR=5`  
`6. LOG_LEVEL_FATAL=6`  
`7. LOG_LEVEL_SILENT=7`  
 
The default log level is `LOG_LEVEL_WARN`.  
To set a logging level, run: `export AWS_KVS_LOG_LEVEL=<LOG_LEVEL>`  
For example, to set `DEBUG` log level, run `export AWS_KVS_LOG_LEVEL=2`

#### How do I set up file logging?  
Run the command: `export AWS_ENABLE_FILE_LOGGING=TRUE`. Log file size, rotation index and log file path can be configured in [Samples.h](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/blob/master/samples/Samples.h)

#### How do I get the offer and answer SDP contents?  
Run this command before starting the application: `export DEBUG_LOG_SDP=TRUE`. This will display the remote and local SDPs in the logs. Another way to extract this is to visit the WebRTC internals in the browser:    
* Chrome: chrome://webrtc-internals/  
* Firefox: about:webrtc

More questions coming soon...

## Signaling

#### `connectSignalingChannelLws()` fails with status code `0x0000000f`. What does this mean?
The status code indicates that the connection timed out. Check if the device is in a bad network. To get more information, run debug version of `libwebsockets` by running `cmake` with `-DCMAKE_BUILD_TYPE=DEBUG` option to understand what could be wrong. If you still need assistance, feel free to open a github issue including information about the network set up, the debug logs and how your application is set up.

#### My application errors out when I delete the signaling channel on the KVS console and restart the application with the same channel name? Why does this happen?  
When a new channel is created, the application caches this information in a signaling file cache. The application does not detect if the channel is deleted and when the same channel name is encountered, the SDK attempts to use the cached value and fails. This is a [known bug](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/issues/660) and we will work to resolve it. In the mean time, deleting the cache file should solve the problem. The file `.SignalingCache_v0` is available in the `build` or the directory from which the application is run.

More questions coming soon...

## ICE / Networking

#### How do I understand how my NAT would behave when I run the application?  
You can run the discoverNatBehavior with network interface name and STUN host name. The application can be found [here](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/tree/master/samples). 

#### How long do selected candidate pairs persist throughout the session?  
When a candidate pair is selected, it will remain selected throughout the lifetime of ice session. However, if the ICE agent moves to a failed state, the application can capture this through [onConnectionStateChange()](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/blob/cc86d5b75dc7a5b80a8c1480fd35513938cbc093/src/include/com/amazonaws/kinesis/video/webrtcclient/Include.h#L919) callback and invoke `restartIce()` which would re-trigger ICE candidate gathering and subsequent steps.

#### How can I get information about the selected ICE local and remote candidates?  
You can use the `rtcPeerConnectionGetMetrics()` API and set `requestedTypeOfStats` to `RTC_STATS_TYPE_LOCAL_CANDIDATE` and `RTC_STATS_TYPE_REMOTE_CANDIDATE`. The stock sample includes a sample implementation of [gathering this information](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/blob/cc86d5b75dc7a5b80a8c1480fd35513938cbc093/samples/Common.c#L43)

More questions Coming soon...

## Media and Data channel

#### How I measure end to end frame latency?
The SDK does not provide any direct API to measure this. One way to do this would be to use RTP timestamp. The SDK uses producer timestamp as RTP timestamp. At the receiver end, the RTP header can be parsed for the timestamp and latency can be measured. Refer to this [issue](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/issues/687#issuecomment-669274565) to get more details