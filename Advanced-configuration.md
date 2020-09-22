Advanced configuration
1. The DIO Control tab
<br>sets the operation to start when the input terminal changes from high to low or low to high.
<br>There are two tabs for the operation to start.
<br>On the first tab, you can set the operation to start, reset the counter, and display the log.
<img width="648" alt="shot_dio1_2020-09-21 14 45 23" src="https://user-images.githubusercontent.com/70492305/93737499-572ce580-fc1e-11ea-9321-2780a3fd7b65.png"><br>
<br>The second tab only sets the behavior to launch.
<img width="640" alt="shot_dio2_2020-09-21 14 46 23" src="https://user-images.githubusercontent.com/70492305/93737496-56944f00-fc1e-11ea-8cd1-a6191046e67b.png"><br>

2. Auto Process tab
<br>Set the operation to start at a fixed time in 1 minute units.
<br>You can also set the input conditions, for example,
<br>turn the fan when the room temperature rises,
<br>turn on or off the light with outdoor brightness, and set it in 1 to 300,000 milliseconds.
<img width="640" alt="shot_autoproce2020-09-21 14 47 15" src="https://user-images.githubusercontent.com/70492305/93737492-5300c800-fc1e-11ea-855f-cc1b9b21173e.png"><br>

3. Email settings(If you have already set up gmail.)
<br>You can operate IOT-House commands and responses in remote locations via gmail.
<br>With this command and response,
<br>you can get high and low states of input terminals, temperature, humidity,
<br>barometric pressure, air quality values ​​and graphs, photos and videos.
<img width="640" alt="shot2020-09-19 13 09 20" src="https://user-images.githubusercontent.com/70492305/93658848-42afe800-fa7a-11ea-88b3-cf31e9ae2f9f.png"><br>
Mail command<br>
To: dokokanodareXX@gmail.com<br>
Subject: iot009<br>
Body: none<br><br>
Mail Response<br>
From：root &lt;dokokanodareXX@gmail.com&gt;<br>Date: Tuesday, September 22, 2020 10:53 10:53<br>To：dokokanodareXX@gmail.com<br>Subject：iot009  IOT-House report<br>
Body: Continued below<br>
==input list==<br>1:火事です=high<br>2:扇風機スイッチ=low<br>3:Input3=high<br>4:出力４と接続=high<br>5:Input5=none<br>6:Input6=none<br>7:Input7=none<br>8:Input8=none<br>9:防犯センサー=high<br>10:Input10=high<br>11:Input11=high<br>13:屋外照度=high<br>14:Input14=none<br>15:Input15=none<br>16:Input16=none<br>17:CPU温度=high<br>18:部屋の温度=low<br>19:部屋の湿度=low<br>20:外気温度=high<br>21:外気湿度=low<br>22:気圧=high<br>23:ガス=high<br>24:空気=low<br>==output list==<br>1:換気扇=high<br>2:電気=low<br>3:Outnput3=low<br>4:入力４と接続=high<br>5:Outnput5=none<br>6:Outnput6=none<br>7:Outnput7=none<br>8:Outnput8=none<br>9:ななちゃん天井電灯<br>10:冷房<br>11:エアコン<br>12:暖房<br>13:天井電気<br>14:サーキュFAN<br>15:散水ポンプ=low<br>16:Outnput16=none<br>17:玄関電灯=low<br>==Other Command==<br>21:CPU Temperature<br>22:GPIO Temperature&amp;Humidity<br>23:No1 Camera Movie<br>24:No1 Camera Picture<br>25:No2 Camera Movie<br>26:No2 Camera Picture<br>27:No3 Camera Movie<br>28:No3 Camera Picture<br>29:Module Camera Movie<br>30:Module Camera Picture<br>31:Twlite Temperature&amp;Humidity<br>32:CPU Temperature&amp;Graph<br>33:GPIO Temperature&amp;Graph<br>34:GPIO Humidity&amp;Graph<br>35:Twlite Temperature&amp;Graph<br>36:Twlite Humidity&amp;Graph<br>37:GPIO Pressure&amp;Graph<br>38:GPIO Gas&amp;Graph<br>39:GPIO IAQ&amp;Graph<br>40:GPIO Last Hour CSV Data<br><br>
If you want a temperature graph.<br>
To: dokokanodareXX@gmail.com<br>
Subject: iot009 33<br>
Body: none<br><br>
Mail Response<br>
From：root &lt;dokokanodareXX@gmail.com&gt;<br>Date: Tuesday, September 22, 2020 12:53 10:53<br>To：dokokanodareXX@gmail.com<br>Subject：iot009  IOT-House report<br>
Body : GPIO Temperature Graph Report<br>
<img width="640" alt="shot_gpio_temp_grap2020-09-22 12 45 51" src="https://user-images.githubusercontent.com/70492305/93842415-c6174680-fcd1-11ea-9d25-9deda268d7ba.png"><br>

