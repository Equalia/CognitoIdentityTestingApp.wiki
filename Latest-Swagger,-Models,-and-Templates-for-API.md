##Swager

```json
swagger: '2.0'
info:
  version: '2016-11-28T19:00:36Z'
  title: Hoverboard
host: hq4u0jmh74.execute-api.us-west-2.amazonaws.com
basePath: /betajs
schemes:
  - https
paths:
  /hoverboard-data/createitemindynamo:
    put:
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: body
          name: CreateItem
          required: true
          schema:
            $ref: '#/definitions/CreateItem'
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Success'
          headers:
            Access-Control-Allow-Origin:
              type: string
      security:
        - HoverboardUsers: []
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Origin: '''*'''
            responseTemplates:
              application/json: "#set($inputRoot = $input.path('$'))\r\n{\r\n  \"message\" : \"Item created in Dynamodb\"\r\n}"
        requestTemplates:
          application/json: |-
            #set($inputRoot = $input.path('$'))
            {
                "operation": "create",
                
                "payload": {
                    "Item": {
                            "UUID": "$context.authorizer.claims.sub",
                            "EMAIL": "$context.authorizer.claims.email",
                            "inithoverbord": "$inputRoot.inithoverbord",
                            "saveturnsstats": "$inputRoot.saveturnsstats",
                            "tampercheck": "$inputRoot.tampercheck",
                            "tripreport": "$inputRoot.tripreport"
                          
                            }
                            },
                            
                "tableName" : "Hoverboard_Data"
                        
                        
            }
        uri: >-
          arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:CreateItem/invocations
        passthroughBehavior: when_no_templates
        httpMethod: POST
        contentHandling: CONVERT_TO_TEXT
        type: aws
    options:
      consumes:
        - application/json
      produces:
        - application/json
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Empty'
          headers:
            Access-Control-Allow-Origin:
              type: string
            Access-Control-Allow-Methods:
              type: string
            Access-Control-Allow-Headers:
              type: string
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Methods: '''PUT,OPTIONS'''
              method.response.header.Access-Control-Allow-Headers: >-
                'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'
              method.response.header.Access-Control-Allow-Origin: '''*'''
        requestTemplates:
          application/json: '{"statusCode": 200}'
        passthroughBehavior: when_no_match
        type: mock
  /hoverboard-data/inithoverboard:
    put:
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: body
          name: InitHoverboard
          required: true
          schema:
            $ref: '#/definitions/InitHoverboard'
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Success'
          headers:
            Access-Control-Allow-Origin:
              type: string
      security:
        - HoverboardUsers: []
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Origin: '''*'''
            responseTemplates:
              application/json: "#set($inputRoot = $input.path('$'))\r\n{\r\n  \"message\" : \"InitHoverboard data loaded onto Dynamodb\"\r\n}"
        requestTemplates:
          application/json: |-
            #set($inputRoot = $input.path('$'))
            {
                "operation": "update",
                
                "payload": {
                    "Key": { 
                            "UUID": "$context.authorizer.claims.sub",
                            "EMAIL": "$context.authorizer.claims.email"
                        },
                    
                    "UpdateExpression": "SET inithoverbord = :inithoverboard_data",
                    "ExpressionAttributeValues": {
                      ":inithoverboard_data": "$inputRoot.inithoverbord"
                  }
                   
            },
                            
                "tableName" : "Hoverboard_Data"
                        
                        
            }
        uri: >-
          arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:InitHoverboard/invocations
        passthroughBehavior: when_no_templates
        httpMethod: POST
        type: aws
    options:
      consumes:
        - application/json
      produces:
        - application/json
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Empty'
          headers:
            Access-Control-Allow-Origin:
              type: string
            Access-Control-Allow-Methods:
              type: string
            Access-Control-Allow-Headers:
              type: string
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Methods: '''PUT,OPTIONS'''
              method.response.header.Access-Control-Allow-Headers: >-
                'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'
              method.response.header.Access-Control-Allow-Origin: '''*'''
        requestTemplates:
          application/json: '{"statusCode": 200}'
        passthroughBehavior: when_no_match
        type: mock
  /hoverboard-data/saveturnsstats:
    put:
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: body
          name: SaveTurnsStats
          required: true
          schema:
            $ref: '#/definitions/SaveTurnsStats'
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Success'
          headers:
            Access-Control-Allow-Origin:
              type: string
            Access-Control-Allow-Methods:
              type: string
            Access-Control-Allow-Headers:
              type: string
      security:
        - HoverboardUsers: []
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Origin: '''*'''
            responseTemplates:
              application/json: "#set($inputRoot = $input.path('$'))\r\n{\r\n  \"message\" : \"SaveTurnsStats data loaded onto Dynamodb\"\r\n}"
        requestTemplates:
          application/json: |-
            #set($inputRoot = $input.path('$'))
            {
                "operation": "update",
                
                "payload": {
                    "Key": { 
                            "UUID": "$context.authorizer.claims.sub",
                            "EMAIL": "$context.authorizer.claims.email"
                        },
                    
                    "UpdateExpression": "SET saveturnsstats = :saveturnsstats_data",
                    "ExpressionAttributeValues": {
                      ":saveturnsstats_data": "$inputRoot.saveturnsstats"
                  }
            },
                            
                "tableName" : "Hoverboard_Data"
                        
            }
        uri: >-
          arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:SaveTurnsStats/invocations
        passthroughBehavior: when_no_templates
        httpMethod: POST
        type: aws
    options:
      consumes:
        - application/json
      produces:
        - application/json
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Empty'
          headers:
            Access-Control-Allow-Origin:
              type: string
            Access-Control-Allow-Methods:
              type: string
            Access-Control-Allow-Headers:
              type: string
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Methods: '''PUT,OPTIONS'''
              method.response.header.Access-Control-Allow-Headers: >-
                'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'
              method.response.header.Access-Control-Allow-Origin: '''*'''
        requestTemplates:
          application/json: '{"statusCode": 200}'
        passthroughBehavior: when_no_match
        type: mock
  /hoverboard-data/tampercheck:
    put:
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: body
          name: TamperCheck
          required: true
          schema:
            $ref: '#/definitions/TamperCheck'
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Success'
          headers:
            Access-Control-Allow-Origin:
              type: string
      security:
        - HoverboardUsers: []
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Origin: '''*'''
            responseTemplates:
              application/json: "#set($inputRoot = $input.path('$'))\r\n{\r\n  \"message\" : \"TamperCheck data loaded onto Dynamodb\"\r\n}"
        requestTemplates:
          application/json: |-
            #set($inputRoot = $input.path('$'))
            {
                "operation": "update",
                
                "payload": {
                    "Key": { 
                            "UUID": "$context.authorizer.claims.sub",
                            "EMAIL": "$context.authorizer.claims.email"
                        },
                    
                    "UpdateExpression": "SET tampercheck = :tampercheck_data",
                    "ExpressionAttributeValues": {
                      ":tampercheck_data": "$inputRoot.tampercheck"
                  }
            },
                            
                "tableName" : "Hoverboard_Data"
                        
            }
        uri: >-
          arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:TamperCheck/invocations
        passthroughBehavior: when_no_templates
        httpMethod: POST
        type: aws
    options:
      consumes:
        - application/json
      produces:
        - application/json
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Empty'
          headers:
            Access-Control-Allow-Origin:
              type: string
            Access-Control-Allow-Methods:
              type: string
            Access-Control-Allow-Headers:
              type: string
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Methods: '''PUT,OPTIONS'''
              method.response.header.Access-Control-Allow-Headers: >-
                'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'
              method.response.header.Access-Control-Allow-Origin: '''*'''
        requestTemplates:
          application/json: '{"statusCode": 200}'
        passthroughBehavior: when_no_match
        type: mock
  /hoverboard-data/tripreport:
    put:
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - in: body
          name: TripReport
          required: true
          schema:
            $ref: '#/definitions/TripReport'
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Success'
          headers:
            Access-Control-Allow-Origin:
              type: string
      security:
        - HoverboardUsers: []
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Origin: '''*'''
            responseTemplates:
              application/json: "#set($inputRoot = $input.path('$'))\r\n{\r\n  \"message\" : \"TripReport data loaded onto Dynamodb\"\r\n}"
        requestTemplates:
          application/json: |-
            #set($inputRoot = $input.path('$'))
            {
                "operation": "update",
                
                "payload": {
                    "Key": { 
                            "UUID": "$context.authorizer.claims.sub",
                            "EMAIL": "$context.authorizer.claims.email"
                        },
                    
                    "UpdateExpression": "SET tripreport = :tripreport_data",
                    "ExpressionAttributeValues": {
                      ":tripreport_data": "$inputRoot.tripreport"
                  }
            },
                            
                "tableName" : "Hoverboard_Data"
                        
            }
        uri: >-
          arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:TripReport/invocations
        passthroughBehavior: when_no_templates
        httpMethod: POST
        type: aws
    options:
      consumes:
        - application/json
      produces:
        - application/json
      responses:
        '200':
          description: 200 response
          schema:
            $ref: '#/definitions/Empty'
          headers:
            Access-Control-Allow-Origin:
              type: string
            Access-Control-Allow-Methods:
              type: string
            Access-Control-Allow-Headers:
              type: string
      x-amazon-apigateway-integration:
        responses:
          default:
            statusCode: '200'
            responseParameters:
              method.response.header.Access-Control-Allow-Methods: '''PUT,OPTIONS'''
              method.response.header.Access-Control-Allow-Headers: >-
                'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'
              method.response.header.Access-Control-Allow-Origin: '''*'''
        requestTemplates:
          application/json: '{"statusCode": 200}'
        passthroughBehavior: when_no_match
        type: mock
securityDefinitions:
  HoverboardUsers:
    type: apiKey
    name: Authorization
    in: header
    x-amazon-apigateway-authtype: cognito_user_pools
    x-amazon-apigateway-authorizer:
      providerARNs:
        - >-
          arn:aws:cognito-idp:us-west-2:491587043499:userpool/us-west-2_gTxlOMxpS
      type: cognito_user_pools
definitions:
  TripReport:
    type: object
    required:
      - Altimeter
      - AmpHoursPerMile
      - BatteryAmpHoursLeft
      - BatteryAmpHoursRight
      - BatteryCurrentActual
      - BatteryCurrentLeft
      - BatteryCurrentRight
      - BatteryTemperatureLeft
      - BatteryTemperatureRight
      - BatteryVoltageActual
      - BatteryVoltageLeft
      - BatteryVoltageRight
      - CellBalancerRight
      - CellTemperatureLeft
      - CellTemperatureRight
      - CellVoltageLeft
      - CellVoltageRight
      - ForceSensorFour
      - ForceSensorOne
      - ForceSensorSum
      - ForceSensorThree
      - ForceSensorTwo
      - GPSLocation
      - GyroSensorX
      - GyroSensorY
      - HeadLightTemperature
      - HeadLightTemperatureLeft
      - HeadLightTemperatureRight
      - HoverBoardMaximumTemperature
      - HoverBoardPower
      - HoverBoardRangeMiles
      - McdTemperature
      - MotorCurrent
      - MotorPower
      - MotorTemperature
      - PlugCurrentActual
      - PlugVoltageActual
      - SonarSensorLeft
      - SonarSensorRight
      - TripAmpHoursUsed
      - TripMilesTraveled
      - UserBoardTemperature
      - UserBoardTemperatureLeft
      - UserBoardTemperatureRight
    properties:
      AmpHoursPerMile:
        type: integer
      TripMilesTraveled:
        type: integer
      TripAmpHoursUsed:
        type: integer
      HoverBoardRangeMiles:
        type: integer
      HoverBoardPower:
        type: integer
      MotorPower:
        type: integer
      MotorCurrent:
        type: integer
      GPSLocation:
        type: integer
      Altimeter:
        type: integer
      GyroSensorX:
        type: integer
      GyroSensorY:
        type: integer
      SonarSensorLeft:
        type: integer
      SonarSensorRight:
        type: integer
      HoverBoardMaximumTemperature:
        type: integer
      MotorTemperature:
        type: integer
      McdTemperature:
        type: integer
      UserBoardTemperature:
        type: integer
      HeadLightTemperature:
        type: integer
      UserBoardTemperatureLeft:
        type: integer
      UserBoardTemperatureRight:
        type: integer
      HeadLightTemperatureLeft:
        type: integer
      HeadLightTemperatureRight:
        type: integer
      ForceSensorOne:
        type: integer
      ForceSensorTwo:
        type: integer
      ForceSensorThree:
        type: integer
      ForceSensorFour:
        type: integer
      ForceSensorSum:
        type: integer
      PlugVoltageActual:
        type: integer
      PlugCurrentActual:
        type: integer
      BatteryVoltageActual:
        type: integer
      BatteryCurrentActual:
        type: integer
      CellVoltageLeft:
        type: integer
      CellTemperatureLeft:
        type: integer
      BatteryTemperatureLeft:
        type: integer
      BatteryVoltageLeft:
        type: integer
      BatteryCurrentLeft:
        type: integer
      BatteryAmpHoursLeft:
        type: integer
      CellVoltageRight:
        type: integer
      CellBalancerRight:
        type: integer
      CellTemperatureRight:
        type: integer
      BatteryTemperatureRight:
        type: integer
      BatteryVoltageRight:
        type: integer
      BatteryCurrentRight:
        type: integer
      BatteryAmpHoursRight:
        type: integer
    title: TripReport
  Empty:
    type: object
    title: Empty Schema
  InitHoverboard:
    type: object
    required:
      - BatteryCapacityLeft
      - BatteryCapacityRight
      - CellNumberInSeries
      - CellVoltageMaximum
      - CellVoltageMinimum
      - CellVoltageNominal
      - ChargerCurrentSetpoint
      - ChargerVoltageSetpoint
      - CurrentLimit
      - HoverBoardNumber
      - HoverBoardOwner
      - ThetaOffset
    properties:
      HoverBoardNumber:
        type: integer
      HoverBoardOwner:
        type: integer
      ThetaOffset:
        type: integer
      CurrentLimit:
        type: integer
      CellNumberInSeries:
        type: integer
      CellVoltageMinimum:
        type: integer
      CellVoltageNominal:
        type: integer
      CellVoltageMaximum:
        type: integer
      BatteryCapacityLeft:
        type: integer
      BatteryCapacityRight:
        type: integer
      ChargerVoltageSetpoint:
        type: integer
      ChargerCurrentSetpoint:
        type: integer
    title: InitHoverboard
  SaveTurnsStats:
    type: object
    required:
      - GroundAngleMeasured
      - HoverBoardCurrent
      - HoverBoardSpeed
      - HoverBoardVoltage
    properties:
      HoverBoardSpeed:
        type: integer
      HoverBoardVoltage:
        type: integer
      HoverBoardCurrent:
        type: integer
      GroundAngleMeasured:
        type: integer
    title: SaveTurnsStats
  CreateItem:
    type: object
    properties:
      inithoverboard:
        type: object
        properties:
          HoverBoardNumber:
            type: integer
          HoverBoardOwner:
            type: integer
          ThetaOffset:
            type: integer
          CurrentLimit:
            type: integer
          CellNumberInSeries:
            type: integer
          CellVoltageMinimum:
            type: integer
          CellVoltageNominal:
            type: integer
          CellVoltageMaximum:
            type: integer
          BatteryCapacityLeft:
            type: integer
          BatteryCapacityRight:
            type: integer
          ChargerVoltageSetpoint:
            type: integer
          ChargerCurrentSetpoint:
            type: integer
      saveturnsstats:
        type: object
        properties:
          HoverBoardSpeed:
            type: integer
          HoverBoardVoltage:
            type: integer
          HoverBoardCurrent:
            type: integer
          GroundAngleMeasured:
            type: integer
      tampercheck:
        type: object
        properties:
          McdBoardPresent:
            type: integer
          BmsBoardPresent:
            type: integer
          UserBoardPresentLeft:
            type: integer
          UserBoardPresentRight:
            type: integer
          BmpsBoardPresentLeft:
            type: integer
          BmpsBoardPresentRight:
            type: integer
      tripreport:
        type: object
        properties:
          AmpHoursPerMile:
            type: integer
          TripMilesTraveled:
            type: integer
          TripAmpHoursUsed:
            type: integer
          HoverBoardRangeMiles:
            type: integer
          HoverBoardPower:
            type: integer
          MotorPower:
            type: integer
          MotorCurrent:
            type: integer
          GPSLocation:
            type: integer
          Altimeter:
            type: integer
          GyroSensorX:
            type: integer
          GyroSensorY:
            type: integer
          SonarSensorLeft:
            type: integer
          SonarSensorRight:
            type: integer
          HoverBoardMaximumTemperature:
            type: integer
          MotorTemperature:
            type: integer
          McdTemperature:
            type: integer
          UserBoardTemperature:
            type: integer
          HeadLightTemperature:
            type: integer
          UserBoardTemperatureLeft:
            type: integer
          UserBoardTemperatureRight:
            type: integer
          HeadLightTemperatureLeft:
            type: integer
          HeadLightTemperatureRight:
            type: integer
          ForceSensorOne:
            type: integer
          ForceSensorTwo:
            type: integer
          ForceSensorThree:
            type: integer
          ForceSensorFour:
            type: integer
          ForceSensorSum:
            type: integer
          PlugVoltageActual:
            type: integer
          PlugCurrentActual:
            type: integer
          BatteryVoltageActual:
            type: integer
          BatteryCurrentActual:
            type: integer
          CellVoltageLeft:
            type: integer
          CellTemperatureLeft:
            type: integer
          BatteryTemperatureLeft:
            type: integer
          BatteryVoltageLeft:
            type: integer
          BatteryCurrentLeft:
            type: integer
          BatteryAmpHoursLeft:
            type: integer
          CellVoltageRight:
            type: integer
          CellBalancerRight:
            type: integer
          CellTemperatureRight:
            type: integer
          BatteryTemperatureRight:
            type: integer
          BatteryVoltageRight:
            type: integer
          BatteryCurrentRight:
            type: integer
          BatteryAmpHoursRight:
            type: integer
    title: CreateItem
  Success:
    type: object
    properties:
      message:
        type: string
    title: Success Schema
  TamperCheck:
    type: object
    required:
      - BmpsBoardPresentLeft
      - BmpsBoardPresentRight
      - BmsBoardPresent
      - McdBoardPresent
      - UserBoardPresentLeft
      - UserBoardPresentRight
    properties:
      McdBoardPresent:
        type: integer
      BmsBoardPresent:
        type: integer
      UserBoardPresentLeft:
        type: integer
      UserBoardPresentRight:
        type: integer
      BmpsBoardPresentLeft:
        type: integer
      BmpsBoardPresentRight:
        type: integer
    title: TamperCheck
```

##Input Models

####CreateItem
```json
{
  
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "CreateItem",
  "type": "object",
       "properties": {
           "inithoverboard": {
               "type": "object",
                "properties": { 
            "HoverBoardNumber":{ "type": "integer" },
            "HoverBoardOwner": { "type": "integer" },
            "ThetaOffset": { "type": "integer" },
            "CurrentLimit": { "type": "integer" },
            "CellNumberInSeries": { "type": "integer" },
            "CellVoltageMinimum": { "type": "integer" },
            "CellVoltageNominal": { "type": "integer" },
            "CellVoltageMaximum": { "type": "integer" },
            "BatteryCapacityLeft": { "type": "integer" },
            "BatteryCapacityRight": { "type": "integer" },
            "ChargerVoltageSetpoint": { "type": "integer" },
            "ChargerCurrentSetpoint": { "type": "integer" }
               }
           },
           
           "saveturnsstats": {
               "type": "object",
                "properties": { 
                    "HoverBoardSpeed" : { "type": "integer" },
                    "HoverBoardVoltage" : { "type": "integer" },
                    "HoverBoardCurrent" : { "type": "integer" },
                    "GroundAngleMeasured" : { "type": "integer" }
                }
           },
           
           "tampercheck": {
               "type": "object",
                "properties": { 
                    "McdBoardPresent" : { "type": "integer" },
                    "BmsBoardPresent" : { "type": "integer" },
                    "UserBoardPresentLeft" : { "type": "integer" },
                    "UserBoardPresentRight" : { "type": "integer" },
                    "BmpsBoardPresentLeft" : { "type": "integer" },
                    "BmpsBoardPresentRight" : { "type": "integer" }
                }
           },
           
           "tripreport": {
               "type": "object",
                "properties": { 
                    "AmpHoursPerMile" : { "type": "integer" },
                        "TripMilesTraveled" : { "type": "integer" },
                        "TripAmpHoursUsed" : { "type": "integer" },
                        "HoverBoardRangeMiles" : { "type": "integer" },
                        "HoverBoardPower" : { "type": "integer" },
                        "MotorPower" : { "type": "integer" },
                        "MotorCurrent" : { "type": "integer" },
                        "GPSLocation" : { "type": "integer" },
                        "Altimeter" : { "type": "integer" },
                        "GyroSensorX" : { "type": "integer" },
                        "GyroSensorY" : { "type": "integer" },
                        "SonarSensorLeft" : { "type": "integer" },
                        "SonarSensorRight" : { "type": "integer" },
                        "HoverBoardMaximumTemperature" : { "type": "integer" },
                        "MotorTemperature" : { "type": "integer" },
                        "McdTemperature" : { "type": "integer" },
                        "UserBoardTemperature" : { "type": "integer" },
                        "HeadLightTemperature" : { "type": "integer" },
                        "UserBoardTemperatureLeft" : { "type": "integer" },
                        "UserBoardTemperatureRight" : { "type": "integer" },
                        "HeadLightTemperatureLeft" : { "type": "integer" },
                        "HeadLightTemperatureRight" : { "type": "integer" },
                        "ForceSensorOne" : { "type": "integer" },
                        "ForceSensorTwo" : { "type": "integer" },
                        "ForceSensorThree" : { "type": "integer" },
                        "ForceSensorFour" : { "type": "integer" },
                        "ForceSensorSum" : { "type": "integer" },
                        "PlugVoltageActual" : { "type": "integer" },
                        "PlugCurrentActual" : { "type": "integer" },
                        "BatteryVoltageActual" : { "type": "integer" },
                        "BatteryCurrentActual" : { "type": "integer" },
                        "CellVoltageLeft" : { "type": "integer" },
                        "CellTemperatureLeft" : { "type": "integer" },
                        "BatteryTemperatureLeft" : { "type": "integer" },
                        "BatteryVoltageLeft" : { "type": "integer" },
                        "BatteryCurrentLeft" : { "type": "integer" },
                        "BatteryAmpHoursLeft" : { "type": "integer" },
                        "CellVoltageRight" : { "type": "integer" },
                        "CellBalancerRight" : { "type": "integer" },
                        "CellTemperatureRight" : { "type": "integer" },
                        "BatteryTemperatureRight" : { "type": "integer" },
                        "BatteryVoltageRight" : { "type": "integer" },
                        "BatteryCurrentRight" : { "type": "integer" },
                        "BatteryAmpHoursRight" : { "type": "integer" }
                }
           }
           
           
    },
  

    "required": ["HoverBoardNumber", "HoverBoardOwner", "ThetaOffset", "CurrentLimit", "CellNumberInSeries", "CellVoltageMinimum", "CellVoltageNominal", "CellVoltageMaximum", "BatteryCapacityLeft", "BatteryCapacityRight", "ChargerVoltageSetpoint", "ChargerCurrentSetpoint", "HoverBoardSpeed", "HoverBoardVoltage", "HoverBoardCurrent", "GroundAngleMeasured", "McdBoardPresent","BmsBoardPresent",  "UserBoardPresentLeft", "UserBoardPresentRight", "BmpsBoardPresentLeft", "BmpsBoardPresentRight",  "AmpHoursPerMile", "TripMilesTraveled", "TripAmpHoursUsed", "HoverBoardRangeMiles", "HoverBoardPower", "MotorPower", "MotorCurrent", "GPSLocation", "Altimeter", "GyroSensorX", "GyroSensorY", "SonarSensorLeft", "SonarSensorRight", "HoverBoardMaximumTemperature", "MotorTemperature","McdTemperature", "UserBoardTemperature", "HeadLightTemperature", "UserBoardTemperatureLeft", "UserBoardTemperatureRight", "HeadLightTemperatureLeft", "HeadLightTemperatureRight", "ForceSensorOne","ForceSensorTwo", "ForceSensorThree", "ForceSensorFour", "ForceSensorSum", "PlugVoltageActual", "PlugCurrentActual", "BatteryVoltageActual", "BatteryCurrentActual", "CellVoltageLeft","CellTemperatureLeft", "BatteryTemperatureLeft", "BatteryVoltageLeft", "BatteryCurrentLeft", "BatteryAmpHoursLeft", "CellVoltageRight", "CellBalancerRight", "CellTemperatureRight","BatteryTemperatureRight", "BatteryVoltageRight", "BatteryCurrentRight", "BatteryAmpHoursRight" ]
}
```

####InitHoverboard
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "InitHoverboard",
  "type": "object",
       "properties": {
            "HoverBoardNumber":{ "type": "integer" },
            "HoverBoardOwner": { "type": "integer" },
            "ThetaOffset": { "type": "integer" },
            "CurrentLimit": { "type": "integer" },
            "CellNumberInSeries": { "type": "integer" },
            "CellVoltageMinimum": { "type": "integer" },
            "CellVoltageNominal": { "type": "integer" },
            "CellVoltageMaximum": { "type": "integer" },
            "BatteryCapacityLeft": { "type": "integer" },
            "BatteryCapacityRight": { "type": "integer" },
            "ChargerVoltageSetpoint": { "type": "integer" },
            "ChargerCurrentSetpoint": { "type": "integer" }
    },
  

    "required": ["HoverBoardNumber", "HoverBoardOwner", "ThetaOffset", "CurrentLimit", "CellNumberInSeries", "CellVoltageMinimum", "CellVoltageNominal", "CellVoltageMaximum", "BatteryCapacityLeft", "BatteryCapacityRight", "ChargerVoltageSetpoint", "ChargerCurrentSetpoint"]
}
```

####SveTurnsStats
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "SaveTurnsStats",
  "type": "object",
  "properties": {
            "HoverBoardSpeed" : { "type": "integer" },
            "HoverBoardVoltage" : { "type": "integer" },
            "HoverBoardCurrent" : { "type": "integer" },
            "GroundAngleMeasured" : { "type": "integer" }
            },
            
            "required": ["HoverBoardSpeed", "HoverBoardVoltage", "HoverBoardCurrent", "GroundAngleMeasured"]
}
```

####TamperCheck
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "TamperCheck",
  "type": "object",
  "properties": {
            "McdBoardPresent" : { "type": "integer" },
            "BmsBoardPresent" : { "type": "integer" },
            "UserBoardPresentLeft" : { "type": "integer" },
            "UserBoardPresentRight" : { "type": "integer" },
            "BmpsBoardPresentLeft" : { "type": "integer" },
            "BmpsBoardPresentRight" : { "type": "integer" }
            },
            
            "required": ["McdBoardPresent", "BmsBoardPresent", "UserBoardPresentLeft", "UserBoardPresentRight", "BmpsBoardPresentLeft", "BmpsBoardPresentRight"]
}
```

####TripReport
```json 
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "TripReport",
  "type": "object",
  "properties": {
 
            "AmpHoursPerMile" : { "type": "integer" },
            "TripMilesTraveled" : { "type": "integer" },
            "TripAmpHoursUsed" : { "type": "integer" },
            "HoverBoardRangeMiles" : { "type": "integer" },
            "HoverBoardPower" : { "type": "integer" },
            "MotorPower" : { "type": "integer" },
            "MotorCurrent" : { "type": "integer" },

            "GPSLocation" : { "type": "integer" },
            "Altimeter" : { "type": "integer" },
            "GyroSensorX" : { "type": "integer" },
            "GyroSensorY" : { "type": "integer" },
            "SonarSensorLeft" : { "type": "integer" },
            "SonarSensorRight" : { "type": "integer" },

            "HoverBoardMaximumTemperature" : { "type": "integer" },
            "MotorTemperature" : { "type": "integer" },
            "McdTemperature" : { "type": "integer" },
            "UserBoardTemperature" : { "type": "integer" },
            "HeadLightTemperature" : { "type": "integer" },
            "UserBoardTemperatureLeft" : { "type": "integer" },
            "UserBoardTemperatureRight" : { "type": "integer" },
            "HeadLightTemperatureLeft" : { "type": "integer" },
            "HeadLightTemperatureRight" : { "type": "integer" },

            "ForceSensorOne" : { "type": "integer" },
            "ForceSensorTwo" : { "type": "integer" },
            "ForceSensorThree" : { "type": "integer" },
            "ForceSensorFour" : { "type": "integer" },
            "ForceSensorSum" : { "type": "integer" },

            "PlugVoltageActual" : { "type": "integer" },
            "PlugCurrentActual" : { "type": "integer" },
            "BatteryVoltageActual" : { "type": "integer" },
            "BatteryCurrentActual" : { "type": "integer" },

            "CellVoltageLeft" : { "type": "integer" },
            "CellTemperatureLeft" : { "type": "integer" },
            "BatteryTemperatureLeft" : { "type": "integer" },
            "BatteryVoltageLeft" : { "type": "integer" },
            "BatteryCurrentLeft" : { "type": "integer" },
            "BatteryAmpHoursLeft" : { "type": "integer" },
            
            "CellVoltageRight" : { "type": "integer" },
            "CellBalancerRight" : { "type": "integer" },
            "CellTemperatureRight" : { "type": "integer" },
            "BatteryTemperatureRight" : { "type": "integer" },
            "BatteryVoltageRight" : { "type": "integer" },
            "BatteryCurrentRight" : { "type": "integer" },
            "BatteryAmpHoursRight" : { "type": "integer" }
  },
  
  "required": ["AmpHoursPerMile", "TripMilesTraveled", "TripAmpHoursUsed", "HoverBoardRangeMiles", "HoverBoardPower", "MotorPower", "MotorCurrent", "GPSLocation", "Altimeter", "GyroSensorX", "GyroSensorY", "SonarSensorLeft", "SonarSensorRight", "HoverBoardMaximumTemperature", "MotorTemperature", "McdTemperature", "UserBoardTemperature", "HeadLightTemperature", "UserBoardTemperatureLeft", "UserBoardTemperatureRight", "HeadLightTemperatureLeft", "HeadLightTemperatureRight", "ForceSensorOne", "ForceSensorTwo", "ForceSensorThree", "ForceSensorFour", "ForceSensorSum", "PlugVoltageActual","PlugCurrentActual", "BatteryVoltageActual", "BatteryCurrentActual", "CellVoltageLeft", "CellTemperatureLeft", "BatteryTemperatureLeft", "BatteryVoltageLeft", "BatteryCurrentLeft", "BatteryAmpHoursLeft", "CellVoltageRight", "CellBalancerRight", "CellTemperatureRight", "BatteryTemperatureRight", "BatteryVoltageRight", "BatteryCurrentRight", "BatteryAmpHoursRight"]
}
```


####Success
```json 
{
  "$schema" : "http://json-schema.org/draft-04/schema#",
  "title" : "Success Schema",
  "type" : "object",
  "properties" : {
    "message" : { "type" : "string" }
  }
}
```

##Templates 

####createitemindynamo
```json
#set($inputRoot = $input.path('$'))
{
    "operation": "create",
    
    "payload": {
        "Item": {
                "UUID": "$context.authorizer.claims.sub",
                "EMAIL": "$context.authorizer.claims.email",
                "inithoverbord": "$inputRoot.inithoverbord",
                "saveturnsstats": "$inputRoot.saveturnsstats",
                "tampercheck": "$inputRoot.tampercheck",
                "tripreport": "$inputRoot.tripreport"
              
                }
                },
                
    "tableName" : "Hoverboard_Data"
            
            
}
```


####inithoverboard
```json
#set($inputRoot = $input.path('$'))
{
    "operation": "update",
    
    "payload": {
        "Key": { 
                "UUID": "$context.authorizer.claims.sub",
                "EMAIL": "$context.authorizer.claims.email"
            },
        
        "UpdateExpression": "SET inithoverbord = :inithoverboard_data",
        "ExpressionAttributeValues": {
          ":inithoverboard_data": "$inputRoot.inithoverbord"
      }
       
},
                
    "tableName" : "Hoverboard_Data"
            
            
}
```

####saveturnsstats
```json
#set($inputRoot = $input.path('$'))
{
    "operation": "update",
    
    "payload": {
        "Key": { 
                "UUID": "$context.authorizer.claims.sub",
                "EMAIL": "$context.authorizer.claims.email"
            },
        
        "UpdateExpression": "SET saveturnsstats = :saveturnsstats_data",
        "ExpressionAttributeValues": {
          ":saveturnsstats_data": "$inputRoot.saveturnsstats"
      }
},
                
    "tableName" : "Hoverboard_Data"
            
}
```

####tampercheck
```json
#set($inputRoot = $input.path('$'))
{
    "operation": "update",
    
    "payload": {
        "Key": { 
                "UUID": "$context.authorizer.claims.sub",
                "EMAIL": "$context.authorizer.claims.email"
            },
        
        "UpdateExpression": "SET tampercheck = :tampercheck_data",
        "ExpressionAttributeValues": {
          ":tampercheck_data": "$inputRoot.tampercheck"
      }
},
                
    "tableName" : "Hoverboard_Data"
            
}
```

####tripreport
```json
#set($inputRoot = $input.path('$'))
{
    "operation": "update",
    
    "payload": {
        "Key": { 
                "UUID": "$context.authorizer.claims.sub",
                "EMAIL": "$context.authorizer.claims.email"
            },
        
        "UpdateExpression": "SET tripreport = :tripreport_data",
        "ExpressionAttributeValues": {
          ":tripreport_data": "$inputRoot.tripreport"
      }
},
                
    "tableName" : "Hoverboard_Data"
            
}
```