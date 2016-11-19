##Template for the TripReport function 

```javascript
#set($inputRoot = $input.path('$'))
{
    "operation": "create",
    
    "payload": {
        "Item": {
                "UUID": "$context.authorizer.claims.sub",
                "EMAIL": "$context.authorizer.claims.email",
                "AmpHoursPerMile" : "$inputRoot.AmpHoursPerMile",
                "TripMilesTraveled" : "$inputRoot.TripMilesTraveled",
                "TripAmpHoursUsed" : "$inputRoot.TripAmpHoursUsed",
                "HoverBoardRangeMiles" : "$inputRoot.HoverBoardRangeMiles",
                "HoverBoardPower" : "$inputRoot.HoverBoardPower",
                "MotorPower" : "$inputRoot.MotorPower",
                "MotorCurrent" : "$inputRoot.MotorCurrent",
                
                "GPSLocation" : "$inputRoot.GPSLocation",
                "Altimeter" : "$inputRoot.Altimeter",
                "GyroSensorX" : "$inputRoot.GyroSensorX",
                "GyroSensorY" : "$inputRoot.GyroSensorY",
                "SonarSensorLeft" : "$inputRoot.SonarSensorLeft",
                "SonarSensorRight" : "$inputRoot.SonarSensorRight",
                
                "HoverBoardMaximumTemperature" : "$inputRoot.HoverBoardMaximumTemperature",
                "MotorTemperature" : "$inputRoot.MotorTemperature",
                "McdTemperature" : "$inputRoot.McdTemperature",
                "UserBoardTemperature" : "$inputRoot.UserBoardTemperature",
                "HeadLightTemperature" : "$inputRoot.HeadLightTemperature",
                "UserBoardTemperatureLeft" : "$inputRoot.UserBoardTemperatureLeft",
                "UserBoardTemperatureRight" : "$inputRoot.UserBoardTemperatureRight",
                "HeadLightTemperatureLeft" : "$inputRoot.HeadLightTemperatureLeft",
                "HeadLightTemperatureRight" : "$inputRoot.HeadLightTemperatureRight",
                
                "ForceSensorOne" : "$inputRoot.ForceSensorOne",
                "ForceSensorTwo" : "$inputRoot.ForceSensorTwo",
                "ForceSensorThree" : "$inputRoot.ForceSensorThree",
                "ForceSensorFour" : "$inputRoot.ForceSensorFour",
                "ForceSensorSum" : "$inputRoot.ForceSensorSum",
                
                "PlugVoltageActual" : "$inputRoot.PlugVoltageActual",
                "PlugCurrentActual" : "$inputRoot.PlugCurrentActual",
                "BatteryVoltageActual" : "$inputRoot.BatteryVoltageActual",
                "BatteryCurrentActual" : "$inputRoot.BatteryCurrentActual",
                
                "CellVoltageLeft" : "$inputRoot.CellVoltageLeft",
                "CellTemperatureLeft" : "$inputRoot.CellTemperatureLeft",
                "BatteryTemperatureLeft" : "$inputRoot.BatteryTemperatureLeft",
                "BatteryVoltageLeft" : "$inputRoot.BatteryVoltageLeft",
                "BatteryCurrentLeft" : "$inputRoot.BatteryCurrentLeft",
                "BatteryAmpHoursLeft" : "$inputRoot.BatteryAmpHoursLeft",
                
                "CellVoltageRight" : "$inputRoot.CellVoltageRight",
                "CellBalancerRight" : "$inputRoot.CellBalancerRight",
                "CellTemperatureRight" : "$inputRoot.CellTemperatureRight",
                "BatteryTemperatureRight" : "$inputRoot.BatteryTemperatureRight",
                "BatteryVoltageRight" : "$inputRoot.BatteryVoltageRight",
                "BatteryCurrentRight" : "$inputRoot.BatteryCurrentRight",
                "BatteryAmpHoursRight" : "$inputRoot.BatteryAmpHoursRight"
                }

            },
                
    "tableName" : "Hoverboard_Data"
            
}
```