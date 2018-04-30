## Command Message

<table>
	<tr><th></th><th></th><th colspan="5">Command Byte</th></tr>
	<tr><th>Group</th><th>Command Type</th><th>0</th><th>1</th><th>2</th><th>3</th><th>4</th></tr>

	<tr>
		<td align="right" rowspan="6">Capture/Control</td>
		<td align="right">Capture</td>
		<td align="center"><sub>Command           </sub><br />0x00       </td>
		<td align="center"><sub>Flash Power       </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Expected Size Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>...               </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Expected Size High</sub><br />0x00 - 0xff</td>
	</tr>
	<tr>
		<td align="right">Slave Capture Rising</td>
		<td align="center"><sub>Command           </sub><br />0x01       </td>
		<td align="center"><sub>Flash Power       </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Expected Size Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>...               </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Expected Size High</sub><br />0x00 - 0xff</td>
	</tr>
	<tr>
		<td align="right">Reset</td>
		<td align="center"><sub>Command</sub><br />0x02</td>
		<td align="center"><sub>Level  </sub><br />0x00 - 0x01</td>
		<td align="center"><sub>Null   </sub><br />0x00</td>
		<td align="center"><sub>Null   </sub><br />0x00</td>
		<td align="center"><sub>Null   </sub><br />0x00</td>
	</tr>
	<tr>
		<td align="right">Flush</td>
		<td align="center"><sub>Command</sub><br />0x03</td>
		<td align="center"><sub>Null   </sub><br />0x00</td>
		<td align="center"><sub>Null   </sub><br />0x00</td>
		<td align="center"><sub>Null   </sub><br />0x00</td>
		<td align="center"><sub>Null   </sub><br />0x00</td>
	</tr>
	<tr>
		<td align="right">Master Capture</td>
		<td align="center"><sub>Command           </sub><br />0x04       </td>
		<td align="center"><sub>Flash Power       </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Expected Size Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>...               </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Expected Size High</sub><br />0x00 - 0xff</td>
	</tr>
	<tr>
		<td align="right">Slave Capture Falling</td>
		<td align="center"><sub>Command           </sub><br />0x05       </td>
		<td align="center"><sub>Flash Power       </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Expected Size Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>...               </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Expected Size High</sub><br />0x00 - 0xff</td>
	</tr>

	<tr>
		<td align="right" rowspan="4">Registers</td>
		<td align="right">Write Register</td>
		<td align="center"><sub>Command     </sub><br />0x10       </td>
		<td align="center"><sub>Address Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Address High</sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Value Low   </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Value High  </sub><br />0x00 - 0xff</td>
	</tr>
	<tr>
		<td align="right">Write Bit</td>
		<td align="center"><sub>Command     </sub><br />0x11       </td>
		<td align="center"><sub>Address Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Address High</sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Bit Index   </sub><br />0x00 - 0x0f</td>
		<td align="center"><sub>Bit Value   </sub><br />0x00 - 0x01</td>
	</tr>
	<tr>
		<td align="right">Queue Register</td>
		<td align="center"><sub>Command     </sub><br />0x12       </td>
		<td align="center"><sub>Address Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Address High</sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Null        </sub><br />0x00       </td>
		<td align="center"><sub>Null        </sub><br />0x00       </td>
	</tr>
	<tr>
		<td align="right">Read Register Page</td>
		<td align="center"><sub>Command     </sub><br />0x13       </td>
		<td align="center"><sub>Page Index  </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Null        </sub><br />0x00       </td>
		<td align="center"><sub>Null        </sub><br />0x00       </td>
		<td align="center"><sub>Null        </sub><br />0x00       </td>
	</tr>

	<tr>
		<td align="right" rowspan="7">I/O</td>
		<td align="right">Write Device</td>
		<td align="center"><sub>Command </sub><br />0x20       </td>
		<td align="center"><sub>Index   </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Value   </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Null    </sub><br />0x00       </td>
		<td align="center"><sub>Null    </sub><br />0x00       </td>
	</tr>
	<tr>
		<td align="right">Queue Device</td>
		<td align="center"><sub>Command </sub><br />0x21       </td>
		<td align="center"><sub>Index   </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Null    </sub><br />0x00       </td>
		<td align="center"><sub>Null    </sub><br />0x00       </td>
		<td align="center"><sub>Null    </sub><br />0x00       </td>
	</tr>
	<tr>
		<td align="right">Initialise Device</td>
		<td align="center"><sub>Command      </sub><br />0x22       </td>
		<td align="center"><sub>Index        </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Configuration</sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Null         </sub><br />0x00       </td>
		<td align="center"><sub>Null         </sub><br />0x00       </td>
	</tr>
	<tr>
		<td align="right">Write Block</td>
		<td align="center"><sub>Command    </sub><br />0x23       </td>
		<td align="center"><sub>Index      </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Length Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>...        </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Length High</sub><br />0x00 - 0xff</td>
	</tr>
	<tr>
		<td align="right">Read Block</td>
		<td align="center"><sub>Command            </sub><br />0x24       </td>
		<td align="center"><sub>Index              </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Maximum Length Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>...                </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Maximum Length High</sub><br />0x00 - 0xff</td>
	</tr>
	<tr>
		<td align="right">Channel</td>
		<td align="center"><sub>Command     </sub><br />0x25       </td>
		<td align="center"><sub>Index       </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Mode        </sub><br />0x00 - 0x01</td>
		<td align="center"><sub>Channel Low </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Channel High</sub><br />0x00 - 0xff</td>
	</tr>
	<tr>
		<td align="right">Query</td>
		<td align="center"><sub>Command </sub><br />0x2f       </td>
		<td align="center"><sub>Index   </sub><br />0x00 - 0xff</td>
		<td align="center"><sub>Null    </sub><br />0x00</td>
		<td align="center"><sub>Null    </sub><br />0x00</td>
		<td align="center"><sub>Null    </sub><br />0x00</td>
	</tr>
</table>


## Command Packet

<table>
<tr><th>            </th><th>Header </th><th>Control (0..1)           </th><th colspan="2">Commands (0..N)       </th><th>Terminator</th></tr>
<tr><th>Description </th><td>Null   </td><td>Capture/Slave/Reset/Flush</td><td>Write/Queue/Initialise</td><td>...</td><td>0xff      </td></tr>
<tr><th>Size (bytes)</th><td>5      </td><td>5                        </td><td>5                     </td><td>...</td><td>1         </td></tr>
</table>

If the command is a "Write Block" then the bytes that follow it are not a 5-byte command block but instead raw data to be written to the device index specified. The length of the raw data is declared in the command.

## Flush Response Packet

<table>
<tr><th>            </th><th>Header        </th><th colspan="3">Registers (0..N)    </th><th colspan="4">Devices (0..N)                      </th></tr>
<tr><th>Description </th><td>Register count</td><td>Address</td><td>Data</td><td>...</td><td>Index</td><td>Length</td><td>Data   </td><td>...</td></tr>
<tr><th>Size (bytes)</th><td>1             </td><td>2      </td><td>2   </td><td>...</td><td>1    </td><td>2     </td><td>0 - 65k</td><td>...</td></tr>
</table>

## Capture Response Packet

<table>
<tr><th>Description </th><td>Image data</td></tr>
<tr><th>Size (bytes)</th><td>0 - 16M   </td></tr>
</table>


## Register Page Response Packet

<table>
<tr><th>Description </th><td>Page of registers</td></tr>
<tr><th>Size (bytes)</th><td>512              </td></tr>
</table>

Unlike other data packets in the protocol, the values in the page are high-low byte order and not low-high.


## Reset

The reset command 0x02 can trigger different levels of reset:
```
0x00: Full chip reset
0x01: Communication buffers reset
````

## Query Camera

Device 0xff can be used to query the camera. The layout for the response is as follows:

<table>
<tr><th>            </th><th colspan="2">Header             </th><th colspan="3">Devices                   </th></tr>
<tr><th>Description </th><td>Header size</td><td>Header Data</td><td>Device count</td><td>Index</td><td>...</td></tr>
<tr><th>Size (bytes)</th><td>1          </td><td>0-255      </td><td>1           </td><td>1    </td><td>...</td></tr>
</table>

If the device flush response is empty (i.e., 0x00 0xff 0x00 0x00) then the default chip configuration and devices are assumed.

### Header Data

When querying the device, the header data will contain the following information and can be extended for future use by simply
increasing the header size (up to a maximum of 255 bytes).

```
0: Chip type     -> 0x00 (v024), 0x01 (mt9)
1: Configuration -> bitmask (see below)
```

**Configuration Bitmask**

| **Bit**         | 7          | 6        | 5        | 4        | 3        | 2        | 1        | 0     |
|----------------:|------------|----------|----------|----------|----------|----------|----------|-------|
| **Description** | Flash mode | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Bayer |


## Device Channels

### Channel
A device can have multiple channels and the command ```0x25``` is used to select which channel to target for configuration, reading and writing. 

A mode of ```0x00``` simply queries the current channel and a mode of ```0x01``` sets the channel to the supplied index.

Either function will result in the following response from the camera.

```
0: Channel low
1: Channel high
2: Type ID low
3: Type ID high
```

Where channel is the current channel and type ID indicates the type of device on that channel.

This allows you to have, for example, a single device index representing temperature sensors. The device then has multiple temperature sensors represented as different channels. Some of the temperature sensors may vary from others and the type ID allows the software to determine which type it is and therefore know how it should communicate with it.

### Query

Sending a query command ```0x2f``` will return the following structure.

```
 0: Index              -> which device was queried
 1: Functionality low  -> bitmask indicating which device functions are supported 0x20 - 0x2f
 2: Functionality high
 3: Channel low        -> number of available channels
 4: Channel high
 5: Reserved 0         -> reserved register for future use
 6: Reserved 1
 7: Reserved 2
 8: Reserved 3
 9: Status 0           -> status flag registers
10: Status 1
11: Status 2
12: Status 3
```

Channels are always zero-indexed and contiguous, so the last channel available is always N - 1. 