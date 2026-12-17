# Harvest-Overseer 
>Built for third space Hack Club! - Week 1️  
_It all started when two unemployed dudes stumbled upon a third, equally unemployed dude. Unburdened by 9-to-5s (erm but we have 9-5s for school) and fuelled by sheer ambition, the trio tries their best to tackle thirdspace._

## Project Overview 
**Harvest-Overseer** is a stationary, comprehensive agricultural monitor that measures soil pH, moisture levels, nutrient concentrations (NPK), and light intensity. It displays the data of the plant and soil's health on an LCD screen to let you easily know what your plant needs. It displays real-time health diagnostics on an integrated LCD screen so you always know exactly what your plants need to thrive.

### Key Features
**Monitors the soil:** Monitors pH balance and NPK (_Nitrogen, Phosphorus, Potassium_) concentrations.\
**Monitors soil humidity:** Measures the humidity of the soil and computes whether you need to water your plant or not.\
**Monitors light intensity:** Tracks daily ambient light exposures to ensure optimal photosynthesis conditions.\
**Display:** Instant visual updates and shows you clearly what your plant needs.\
**Battery Powered:** Sensor node is battery powered.  

## Usage
- Master
  - Act as primary monitor for all nodes
  - Display stats
  - Receive data from all the nodes
  - Plugged into wall power at all times

- Node
  - Hub for all the sensors
  - Use as many as needed for different sensors
  - Battery powered and rechargeable via USB-C or just plug into wall power

## PCB & Hardware Architecture 
### Master Node (the screen part)
The Master Node receives sensor data, handles system logic, and drives the local LCD status display.
+ <ins>MCU</ins> `ESP32-S3-WROOM-1-N16R8` connects to sensor node to receive data and drive display.
+ <ins>Display</ins> `7-Pin SPI lcd` 3.5 Inch 480*320 SPI TFT LCD Module.
+ <ins>Power</ins> `TP4056 charging power module board` for USB-C power and battery charging, and a `TPS7133Q` (LDO) that converts 4.2V to 3.3V.

_Master Unit PCB and Schematics_
<table>
  <tr>
    <td align="center">
      <img width="400" alt="Master Node Schematic" src="Assets/MasterUnit_Schematic.png"><br>
      Schematic
    </td>
    <td align="center">
      <img width="400" alt="Master Node PCB Trace Routing" src="Assets/MasterUnit_PCBTraceRouting.png"><br>
      PCB Trace Routing
    </td>
  </tr>
  <tr>
    <td align="center">
       <img width="400" alt="Master Node 3D PCB Render (Top view)" src="Assets/MasterUnit_3DPCBRender(Top view).png"><br>
      3D PCB Render (Top view)
    </td>
    <td align="center">
      <img width="400" alt="Master Node PCB Render (Bottom view)" src="Assets/MasterUnit_3DPCBRender(Bottom view).png"><br>
      3D PCB Render (Bottom view)
    </td>
  </tr>
</table>

### Sensor Node
The Sensor Node is an autonomous, low-power unit placed in the soil bed to read the pH, moisture, light, and NPK levels, transmitting readings via ESP-NOW back to the Master Node.

#### Components
+ <ins>MCU</ins> `ESP32-C3-WROOM-02` (compact RISC-V Wi-Fi/BLE MCU) for reading sensors and beaming data to the Master Node.
+ <ins>Power Management</ins> `MCP73871-2CC`, a LiPo/Li-ion charge manager with automatic power path management, allowing simultaneous solar/USB power supply and battery charging.
+ <ins>Timer</ins> `TPL5110`, a system timer that completely cuts off power to the entire node until a scheduled wake interval, reducing standby drain to extend battery life.
+ <ins>Another High-Efficiency Power Management Component</ins>, the `DMG3415U` (P-Channel MOSFET) used to physically power down high-draw soil sensors when the node is sleeping.
+ <ins>Voltage Regulation (LDO)</ins> `HT7333` (Low quiescent current 3.3V regulator for logic and sensor rails).

#### Connectors & Peripherals 
+ <ins>USB-C Interface</ins> a `USB4085` GCT 16-pin USB-C receptacle for charging and power delivery.
+ <ins>Sensor Terminal Blocks</ins> `WAGO 233 Series` tool-less spring-cage terminals for wiring of soil sensors.

<table>
  <tr>
    <td align="center">
      <img width="800" alt="Sensor Node Schematic" src="Assets/SensorNode_Schematic.png"><br>
      Schematic
    </td>
  </tr>
</table>
<table>
  <tr>
    <td align="center">
       <img width="400" alt="image" src="https://github.com/user-attachments/assets/bbe8f1d0-461f-4327-b366-43e8302f8f96" /><br>
      PCB Trace Routing
    </td>
    <td align="center">
      <img width="400" alt="Sensor Node PCB Render" src="Assets/SensorNode_3DPCBRenderNew.png"><br>
      3D PCB Render
    </td>
  </tr>
</table>
<table>
  <tr>
    <td align="center">
       <img width="400" alt="Sensor Node 3D Model" src="Assets/SensorNode_3DModel1.png"><br>
      3D Model
    </td>
    <td align="center">
      <img width="400" alt="Sensor Node PCB Render" src="Assets/SensorNode_3DModel2.png"><br>
      3D Model
    </td>
  </tr>
</table>

## Display & User Interface
`DLS24035B` for the display (3.5 Inch 480*320 SPI TFT LCD Module with ILI9488 Driver) with a custom case model.
<table>
  <tr>
    <td align="center">
      <img  width="400" alt="Angle 2" src="Assets/DisplayCase 1.png"><br>
      Front View
    </td>
    <td align="center">
      <img  width="400" alt="Angle 2" src="Assets/DisplayCase 2.png"><br>
      Bottom View
    </td>
  </tr>
</table>

_Here's a photo of the Master Node PCB in the case._
<table>
  <tr>
    <td align="center">
      <img width="400" alt="3D PCB in case" src="Assets/MasterUnitInCase.png"><br>
      Master Node 3D PCB in case
    </td>
  </tr>
</table>

_Some display ui (done in the Figma software)_
<table>
  <tr>
    <td align="center">
      <img width="400" alt="Plant is helth" src="Assets/Plant Gif.gif"><br>
      Plant in good helth
    </td>
    <td align="center">
      <img width="400" alt="Plant is unhelth" src="Assets/Plant Unhelth.jpeg"><br>
      Plant is unhelth
    </td>
  </tr>
</table>

## Components Used
+ ESP32-S3-WROOM-1-N16N
+ 14-pin socket (Conn_01x14_Socket)
+ TP4056 charging power module board
+ TPS7133Q LDO
+ ESP32-C3-WROOM-02
+ MCP73871-2CC
+ TPL5110
+ DMG3415U
+ HT7333_C2684634
+ USB-C receptacle GCT_USB4085
+ Terminal block WAGO_233-508_2x08
+ Terminal block WAGO_233-508_2x04
+ Button switch SW_SPST_B3U-1000P
+ LED_SMD_0603
+ 10µF capacitor SMD 0402
+ 68k, 10k, 2k, 100k, 5.1k resistor SMD 0603
+ 470R resistor SMD 0402
+ DLS24035B (3.5inch 480*320 SPI TFT LCD Module with ILI9488 Driver)

## BOM
| Item | Parts | Qty | Price per unit (USD) | Price per lot (usd) | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Capacitor | 1uF 0603 | 1 | 0.11 | 2.27 | https://www.aliexpress.com/item/1005012364450156.html?spm=a2g0o.productlist.main.2.577b2Ap82Ap8Qh&algo_pvid=946c05a8-0859-4165-ab65-e3360814ce5e&pdp_ext_f=%7B%22order%22%3A%221526%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005012364450156%7C_p_origin_prod%3A |
| UART Connector | Conn_01x04_Pin | 1 | 0.23 | 2.33 | https://www.aliexpress.com/item/1005012115588289.html?spm=a2g0o.productlist.main.32.68363f3c17faeA&algo_pvid=cbfab4e6-e8e9-47e6-b614-e493c161c504&algo_exp_id=cbfab4e6-e8e9-47e6-b614-e493c161c504-29&pdp_ext_f=%7B%22order%22%3A%2212%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%211.82%211.09%21%21%2112.08%217.24%21%40212a6e2917963617910245142e1cbf%2112000057555204964%21sea%21MY%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3Abf147430%3Bm03_new_user%3A-29895%3BpisId%3A5000000220736561&curPageLogUid=jiLsbgycI9t5&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005012115588289%7C_p_origin_prod%3A |
| Connector socket for lcd | Conn_01x14_Socket | 1 | 0.36 | 2.89 | https://www.aliexpress.com/item/1005003610333849.html?spm=a2g0o.detail.pcDetailTopMoreOtherSeller.7.76bfLYLRLYLRbV&gps-id=pcDetailTopMoreOtherSeller&scm=1007.40050.354490.0&scm_id=1007.40050.354490.0&scm-url=1007.40050.354490.0&pvid=83809f3f-f311-456f-94fd-3ce2e4b55db2&_t=gps-id%3ApcDetailTopMoreOtherSeller%2Cscm-url%3A1007.40050.354490.0%2Cpvid%3A83809f3f-f311-456f-94fd-3ce2e4b55db2%2Ctpp_buckets%3A668%232846%238116%232002&pdp_ext_f=%7B%22order%22%3A%224249%22%2C%22eval%22%3A%221%22%2C%22sceneId%22%3A%2230050%22%2C%22fromPage%22%3A%22recommend%22%7D&utparam-url=scene%3ApcDetailTopMoreOtherSeller%7Cquery_from%3A%7Cx_object_id%3A1005003610333849%7C_p_origin_prod%3A |
| Side button | MJTP1243 | 1 | 0.42 | 0.42 | https://www.digikey.com/en/products/detail/apem-inc/MJTP1243/1798039 |
| Button | TS-1101-C-W | 1 | 0.04 | 0.40 | https://item.szlcsc.com/300030.html |
| Boot Button | TS-1101-C-W | 1 | 0.04 | 0.40 | https://item.szlcsc.com/300030.html |
| Charging module | TP4056 module | 1 | 1.73 | 1.73 | https://www.aliexpress.com/item/1005005982385924.html?spm=a2g0o.productlist.main.3.7f682a222enHh1&algo_pvid=7614f266-faac-4be1-a3ac-75c486744712&pdp_ext_f=%7B%22order%22%3A%222219%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005005982385924%7C_p_origin_prod%3A |
| MCU | ESP32-S3-WROOM-1-N16R8 | 1 | 4.78 | 4.78 | https://www.aliexpress.com/item/1005005230800143.html?spm=a2g0o.productlist.main.21.3f417502YJiHgl&algo_pvid=db930d4a-3900-4c14-997e-df0141e19033&pdp_ext_f=%7B%22order%22%3A%22617%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005005230800143%7C_p_origin_prod%3A |
| Voltage Regulator | TPS7133 | 1 | 15.36 | 15.36 | https://www.aliexpress.com/item/1005012324115212.html?spm=a2g0o.productlist.main.1.3046OpgEOpgETK&algo_pvid=eff32f74-5208-422b-970b-f6b5747a5dbe&pdp_ext_f=%7B%22order%22%3A%22-1%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005012324115212%7C_p_origin_prod%3A |
| Resistor | 10k 0603 | 4 | 0.01 | 1.36 | https://www.aliexpress.com/item/1005005677654015.html?spm=a2g0o.productlist.main.2.7e2f387fSyQjNj&algo_pvid=7834bbc1-d0dd-4fd8-955d-7775edc6f4eb&pdp_ext_f=%7B%22order%22%3A%223256%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005005677654015%7C_p_origin_prod%3A |
| MCU | ESP32-C3-WROOM-02 | 1 | 1.80 | 1.80 | https://www.aliexpress.com/item/1005003181553659.html |
| 2.54mm Female Header | Conn_01x08_Socket | 2 | 0.15 | 0.75 | https://www.aliexpress.com/w/wholesale-2.54mm-female-header.html |
| 2.54mm Female Header | Conn_01x04_Socket | 1 | 0.10 | 0.50 | https://www.aliexpress.com/w/wholesale-2.54mm-female-header.html |
| 2.54mm Female Header | Conn_01x02_Socket | 1 | 0.08 | 0.40 | https://www.aliexpress.com/w/wholesale-2.54mm-female-header.html |
| LiPo/Li-ion Battery Management IC | MCP73871-2CC | 1 | 2.20 | 2.20 | https://www.aliexpress.com/item/1005009931582723.html |
| Ultra-Low-Power Timer | TPL5110 | 1 | 3.50 | 3.50 | https://www.aliexpress.com/item/1005009324980307.html |
| P-Channel MOSFET | DMG3415U | 1 | 0.09 | 8.50 | https://www.aliexpress.com/item/1005009968198030.html |
| Low-Power LDO | HT7333_C2684634 | 1 | 0.10 | 1.00 | https://www.aliexpress.com/item/32697055615.html |
| USB-C Receptacle | GCT_USB4085 | 1 | 0.35 | 1.75 | https://www.aliexpress.com/w/wholesale-16p-usb-c-receptacle.html |
| Terminal block | WAGO_233-508_2x08 | 1 | 1.20 | 1.20 | https://www.aliexpress.com/w/wholesale-wago-233.html |
| Terminal block | WAGO_233-508_2x04 | 1 | 0.70 | 0.70 | https://www.aliexpress.com/w/wholesale-wago-233.html |
| Button switch | SW_SPST_B3U-1000P | 2 | 0.10 | 1.00 | https://www.aliexpress.com/w/wholesale-smd-tactile-switch.html |
| LED | SMD_0603 | 3 | 0.01 | 0.80 | https://www.aliexpress.com/w/wholesale-0603-smd-led.html |
| Ceramic Capacitor SMD | 10µF 0402 | 3 | 0.01 | 0.90 | https://www.aliexpress.com/w/wholesale-0402-10uf.html |
| Ceramic Resistor SMD | 68k 0603 | 1 | 0.01 | 0.50 | https://www.aliexpress.com/w/wholesale-smd-resistor-sample-book.html |
| Ceramic Resistor SMD | 10k 0603 | 4 | 0.01 | 0.50 | https://www.aliexpress.com/w/wholesale-smd-resistor-sample-book.html |
| Ceramic Resistor SMD | 2k 0603 | 1 | 0.01 | 0.50 | https://www.aliexpress.com/w/wholesale-smd-resistor-sample-book.html |
| Ceramic Resistor SMD | 100k 0603 | 1 | 0.01 | 0.50 | https://www.aliexpress.com/w/wholesale-smd-resistor-sample-book.html |
| Ceramic Resistor SMD | 5.1k 0603 | 2 | 0.01 | 0.50 | https://www.aliexpress.com/w/wholesale-smd-resistor-sample-book.html |
| Ceramic Resistor SMD | 470R 0402 | 3 | 0.01 | 0.50 | https://www.aliexpress.com/w/wholesale-smd-resistor-sample-book.html |
| Liquid Crystal Display | 3.5 inch ILI9488 DLS24035B | 1 | 11.02 | 11.02 | https://www.aliexpress.com/item/1005004995246210.html?src=google&src=google&albch=shopping&acnt=677-394-9260&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=_oFgTQeV&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en1005004995246210&ds_e_product_merchant_id=5853011301&ds_e_product_country=MY&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=23838574272&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=23838597993&gbraid=0AAAABCtupDNs5V0ThaAf6JEVSN0jM4tdZ |
| Master Node PCB | jlcpcb | 5 | 0.80 | 4.00 | https://cart.jlcpcb.com/shopcart/cart/ |
| Sensor Node PCB | jlcpcb | 5 | 1.6 | 8.00 | https://cart.jlcpcb.com/shopcart/cart/ |
|3D Printed Case	| 3D Printed Case (master)	| 1 |	5.55|	5.55|	https://jlc3dp.com/3d-printing-quote|
|3D Printed Case	|3D Printed Case (node)|	1|	4.32|	4.32|	https://jlc3dp.com/3d-printing-quote|
|Adhesive|	Super Glue|	1	|2.60|	2.60	|https://www.aliexpress.com/item/1005011581145302.html?src=google&src=google&albch=shopping&acnt=677-394-9260&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=_oFgTQeV&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en1005011581145302&ds_e_product_merchant_id=5853011301&ds_e_product_country=MY&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=23838574272&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=23838597993&gbraid=0AAAABCtupDNs5V0ThaAf6JEVSN0jM4tdZ|
|M1 Screws|	8mm M1 Screws|	6	|0.17|	1.77	|https://www.aliexpress.com/item/1005008741042423.html?spm=a2g0o.productlist.main.22.30b65acd939RAp&aem_p4p_detail=202612080800255758706855333640000424287&algo_pvid=9855e3a9-a880-4342-a4a9-d45df9f6e8fd&algo_exp_id=9855e3a9-a880-4342-a4a9-d45df9f6e8fd-19&pdp_ext_f=%7B%22order%22%3A%221143%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%210.94%210.61%21%21%216.23%214.05%21%402140cf5017967456252716097e0c66%2112000046475837578%21sea%21MY%218058344231%21X%211%210%21n_tag%3A-29911%3Bd%3Abf147430%3Bm03_new_user%3A-29895&curPageLogUid=nOyHro6wlFhg&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005008741042423%7C_p_origin_prod%3A&search_p4p_id=202612080800255758706855333640000424287_5|
|M1 Heat Insert	|threaded heat insert nut	|6|	0.18|	1.10|	https://www.aliexpress.com/item/1005007653131713.html?spm=a2g0o.productlist.main.1.7cc0455b5mWoIP&algo_pvid=162fd715-6303-4deb-a602-f5b0e6050d0b&algo_exp_id=162fd715-6303-4deb-a602-f5b0e6050d0b-0&pdp_ext_f=%7B%22order%22%3A%228621%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%210.99%210.48%21%21%210.99%210.48%21%402102f7bd17967451088967065e0ec5%2112000041667111500%21sea%21MY%218058344231%21X%211%210%21n_tag%3A-29911%3Bd%3Abf147430%3Bm03_new_user%3A-29895%3BpisId%3A5000000222006701&curPageLogUid=vnpv1VEsBxoz&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007653131713%7C_p_origin_prod%3A|
| Shipping | jlcpcb + aliexpress | - | 16.80 | 16.80 | - |
| **Grand Total** | - | - | **88.30** | **115.10** | - |
