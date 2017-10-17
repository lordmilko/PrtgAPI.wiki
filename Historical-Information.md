### Contents
* [C#](#c)
    * [Sensor History](#sensor-history)
    * [Modification History](#modification-history)
* [PowerShell](#powershell)
    * [Sensor History](#sensor-history-1)
    * [Modification History](#modification-history-1)

## C&#35;

### Sensor History

Historic channel values of a sensor can be retrieved using the `GetSensorHistory` method. The `GetSensorHistory` method allows you to specify a custom date range and averaging interval for the historic records to be retrieved.

```c#
//Get historic channel data for the sensor with ID 1041
var history = client.GetSensorHistory(1041);
```

By default, `GetSensorHistory` will average using 300 seconds (5 minutes), and retrieve records for the past 60 minutes. If an average of `0` is specified, PRTG will return historic channel data using the normal interval defined on the sensor.

```c#
//Get historic channel data for the sensor with ID 1041 according to the sensor's actual interval,
//for the time period of 1 hour, 3 hours ago
var history = client.GetSensorHistory(1041, 0, DateTime.Now.AddHours(-3), DateTime.Now.AddHours(-2));
```

`GetSensorHistory` returns a `List<SensorHistoryData`. Each `SensorHistoryData` record contains a `ChannelRecords` property, listing all the values each channel of the sensor had at the specified time period.

```c#
//Display all values the "Total" channel had over the past 24 hours

var history = client.GetSensorHistory(1041, 0);

var totalChannelRecords = history.SelectMany(r => r.ChannelRecords.Where(c => c.Name == "Total"));

Console.WriteLine("Values for channel 'Total' over the past 24 hours:");

foreach(var record in totalChannelRecords)
{
    Console.WriteLine($"{record.DateTime}: {record.Value}";
}
```

### Modification History

Details of every setting modification done to an object (as listed on the *History* tab within the PRTG UI) can be retrieved using the `GetModificationHistory` method.

```c#
//Retrieve a list of all modifications ever performed on the object with ID 1050
var modifications = client.GetModificationHistory(1050);
```
Each `ModificationEvent` object details the Object ID that was modified, the date the modification occurred, who did it, and what they did.

## PowerShell

### Sensor History

Historic channel values for a sensor can be retrieved using the `Get-SensorHistory` cmdlet

```powershell
C:\> Get-Sensor -Tags wmicpu* -count 1 | Get-SensorHistory

DateTime               SensorId  Total(%) Processor1(%) Processor2(%) Coverage(%)
--------               --------  -------- ------------- ------------- -----------
17/10/2017 10:00:03 PM 2001      30       20            10            100
17/10/2017 10:01:03 PM 2001      40       26            14            100
17/10/2017 10:01:03 PM 2001      42       27            15            100
...
```
By default, `Get-SensorHistory` will return records for the past 60 minutes averaged according to the normal scanning interval defined on the sensor. It is possible to average values together however (for example, viewing what the values were every 5 minutes) using the `-Average` parameter.

```powershell
# Retrieve all historic channel records for the past hour, displaying the average value every 5 minutes
Get-Sensor -Tags wmicpu* -count 1 | Get-SensorHistory -Average 300
```
The start and end times for the period to retrieve data for can be additionally modified using the `-StartDate` and `-EndDate` parameters respectively.

PrtgAPI dynamically generates a table and list view for sensor requested, for ease of display. Attempting to retrieve multiple historic records of different sensor types at once is not recommended, as PrtgAPI will be unable to display these records in a table together.

All channels displayed in `Get-SensorHistory` results contain their units displayed in brackets next to their column names. This is for display purposes only, and as such should be omitted if you wish to filter the results based on a channel

```powershell
# Show all times over the past 3 hours when the Total CPU of a sensor was greater than 30
Get-Sensor -Tags wmicpu* -count 1 | Get-SensorHistory -StartDate (get-date).addhours(-3) | where total -gt 30
```

### Modification History

Details of every setting modification done to an object (as listed on the *History* tab within the PRTG UI) can be retrieved using the `GetModificationHistory` cmdlet.

```powershell
ObjectId DateTime              UserName                  Message
-------- --------              --------                  -------
    2001 26/03/2017 3:40:20 PM PRTG System Administrator Created. 17.3.33.2830
    2001 26/03/2017 3:55:33 PM PRTG System Administrator Edited.
    2001 26/03/2017 3:55:33 PM PRTG System Administrator Subnode Edited. Channel ID: 0 limitmaxerror:90 limitmode:1
```

## See Also

* [[Sensors]]
* [[Devices]]
* [[Groups]]
* [[Probes]]