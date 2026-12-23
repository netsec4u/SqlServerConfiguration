---
document type: cmdlet
external help file: SqlServerConfiguration-Help.xml
HelpUri: https://github.com/netsec4u/SqlServerConfiguration/blob/main/docs/Get-SqlCEIP.md
Locale: en-US
Module Name: SqlServerConfiguration
ms.date: 12/21/2026
PlatyPS schema version: 2024-05-01
title: Get-SqlCEIP
---

# Get-SqlCEIP

## SYNOPSIS

Get the SQL Server Customer Experience Improvement Program (CEIP) settings for a specified SQL Server instance.

## SYNTAX

### ServerInstance (Default)

```
Get-SqlCEIP
  -ServerInstance <string> [<CommonParameters>]
```

### SmoServerObject

```
Get-SqlCEIP
  -SmoServerObject <Server> [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases"
  None

## DESCRIPTION

This cmdlet retrieves the current CEIP settings for a specified SQL Server instance, including customer feedback reporting, error reporting, and error dump directory configurations.

## EXAMPLES

### Example 1

```powershell
Get-SqlCEIP -ServerInstance MyServer
```

Gets the CEIP settings from MyServer.

### Example 2

```powershell
$SmoServer = Connect-SmoServer -ServerInstance MyServer
Get-SqlCEIP -SmoServerObject $SmoServer
```

Gets the CEIP settings from the specified SmoServer object.

## PARAMETERS

### -ServerInstance

The SQL Server instance from which to retrieve the CEIP settings.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: ServerInstance
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -SmoServerObject

The SmoServer object from which to retrieve the CEIP settings.

```yaml
Type: Microsoft.SqlServer.Management.Smo.Server
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: SmoServerObject
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable,
-InformationAction, -InformationVariable, -OutBuffer, -OutVariable, -PipelineVariable,
-ProgressAction, -Verbose, -WarningAction, and -WarningVariable. For more information, see
[about_CommonParameters](https://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### SqlServerConfiguration.SqlCEIP



## NOTES



## RELATED LINKS



