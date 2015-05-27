# USB Protocol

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
		<td align="right">Reset Chip</td>
		<td align="center"><sub>Command</sub><br />0x02</td>
		<td align="center"><sub>Null   </sub><br />0x00</td>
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
		<td align="right" rowspan="4">I/O</td>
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


## Query Device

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

| Byte  | Name          | Type     | Description    |
|:-----:|---------------|----------|----------------|
| 0     | Chip Type     | Value    | 0x00 = v024    |
| 1     | Configuration | Bitmask  | See below      |

**Configuration Bitmask**

| **Bit**         | 7        | 6        | 5        | 4        | 3        | 2        | 1        | 0     |
|----------------:|----------|----------|----------|----------|----------|----------|----------|-------|
| **Description** | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Bayer |