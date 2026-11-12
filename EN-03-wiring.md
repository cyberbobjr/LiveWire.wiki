> Version française : [Raccordement](https://github.com/cyberbobjr/LiveWire/wiki/FR-03-raccordement)

# Wiring

Devices are linked to an inverter with electric wire. The house itself needs no wiring: any appliance within range of the inverter is powered.

## Step by step

1. Craft the devices (see [Recipes](https://github.com/cyberbobjr/LiveWire/wiki/EN-08-recipes)) and place them with the furniture cursor. Connecting a device needs a **screwdriver**, electric wire, and the device's Electrical level (see [Equipment](https://github.com/cyberbobjr/LiveWire/wiki/EN-02-equipment)). The first connection of an inverter, which puts it into service, needs Electrical 3.
2. Right-click a device, then **LiveWire**, then the device name. It shows "Connected to the inverter N tiles away" or "Not connected". Then choose **Connect to an inverter**: one line per inverter in range, "Inverter N tiles away (k wires)".
3. Or right-click the inverter and choose **Connect equipment**: a list of free equipment in range with distance and number of wires. **Disconnect equipment** does the opposite.

![The LiveWire menu on the inverter](https://raw.githubusercontent.com/cyberbobjr/LiveWire/main/docs/images/screenshots/shot1.png)

## Wire cost

Electric wire `Base.ElectricWire`: **1 wire per 4 tiles of distance, rounded up, at least 1** (sandbox `WirePerTiles`; 0 = free).

| Distance | Calculation | Wires |
|---|---|---|
| 4 tiles | 4 / 4 = 1 | 1 |
| 9 tiles | 9 / 4 = 2.25, rounded up | 3 |
| 12 tiles | 12 / 4 = 3 | 3 |

## Range and limits

| Item | Value |
|---|---|
| Cable range | 12 tiles horizontally (sandbox `LinkRange`, 4-30), and 3 floors up or down by default (sandbox `LinkVerticalRange`, 0-10; 0 = same floor). The same range applies to coupling inverters |
| Inverters per network | One master inverter, plus up to 3 coupled inverters (4 in total). See [Optional Equipment](https://github.com/cyberbobjr/LiveWire/wiki/EN-06-optional-equipment#parallel-inverters-coupling) |
| Breakers per network | 1 |
| Alarms per network | 1 |
| Management computers per network | 1 |
| Backup generators per network | 1 |

## Vanilla generator and computer

The vanilla generator (backup) and the vanilla desktop computer (management) are linked the same way, from their own right-click menu: **LiveWire**, then **Backup generator** or **Management computer**, then **Connect to an inverter**. The backup generator's menu is described in [Optional Equipment](https://github.com/cyberbobjr/LiveWire/wiki/EN-06-optional-equipment).

## Unlinking, picking up and turning

- Unlinking a device, or picking it up, gives its electric wires back ("electric wire(s) recovered").
- Picking up the inverter disconnects its whole network, and the wires of the network come back.
- Turning the inverter keeps its links.
- Picking up a source keeps its condition; placed again, it is "Not connected".

## Inverter right-click menu

Open the inverter screen, Turn On / Turn Off, Reset (after a trip), Show the powered area (a cyan circle on the ground), Connect equipment, Disconnect equipment, Soundproof the inverter (or Remove the soundproofing), Inspect, Repair, Overhaul, Rename network.

Inverters that are coupled to a master show Uncouple instead of the coupling options.

## Wire equipment from one window

Click a LiveWire device directly, and its screen opens: the inverter opens its screen, a power bank its LCD, a breaker its electrical panel. Solar panels, wind turbines, water wheels, pumps and alarms open their own LCD. Each of these screens has a **Connections** button (on the inverter, the power bank and the breaker, it is on the screen itself). That button opens the shared window.

In the window, choose an inverter, select equipment, then **Connect** or **Disconnect**. Your character walks to the equipment; wire costs and skill requirements still apply. The window stays open for the next device. **Refresh** finds newly placed equipment. Devices on another network are labelled; disconnect them from that network first.

Right-click menus remain available. Inverter coupling and pump barrels keep their specific controls.

## See also

[Equipment](https://github.com/cyberbobjr/LiveWire/wiki/EN-02-equipment) - [Inverter Screen and Software](https://github.com/cyberbobjr/LiveWire/wiki/EN-05-inverter-screen-and-software) - [Optional Equipment](https://github.com/cyberbobjr/LiveWire/wiki/EN-06-optional-equipment) - [Sandbox Options](https://github.com/cyberbobjr/LiveWire/wiki/EN-11-sandbox-options) - [LiveWire Extended](https://github.com/cyberbobjr/LiveWire/wiki/EN-14-livewire-extended)
