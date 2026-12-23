---
document type: cmdlet
external help file: SqlServerConfiguration-Help.xml
HelpUri: https://github.com/netsec4u/SqlServerConfiguration/blob/main/docs/Disable-SqlAlwaysOnAvailabilityGroup.md
Locale: en-US
Module Name: SqlServerConfiguration
ms.date: 12/21/2026
PlatyPS schema version: 2024-05-01
title: Disable-SqlAlwaysOnAvailabilityGroup
---

# Disable-SqlAlwaysOnAvailabilityGroup

## SYNOPSIS

Disables the Always On availability group on a SQL Server instance.

## SYNTAX

### ServerInstance (Default)

```
Disable-SqlAlwaysOnAvailabilityGroup
  -ServerInstance <string>
  [-ServiceRestart]
  [-WhatIf]
  [-Confirm]
  [<CommonParameters>]
```

### SmoServerObject

```
Disable-SqlAlwaysOnAvailabilityGroup
  -SmoServerObject <Server>
  [-ServiceRestart]
  [-WhatIf]
  [-Confirm]
  [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases:
  None

## DESCRIPTION

Disables the Always On availability group on a SQL Server instance.

## EXAMPLES

### Example 1

```powershell
Disable-SqlAlwaysOnAvailabilityGroup -ServerInstance MyServer
```

Disables the Always On availability group on MyServer.

### Example 2

```powershell
$SmoServer = Connect-SmoServer -ServerInstance MyServer
Disable-SqlAlwaysOnAvailabilityGroup -SmoServerObject $SmoServer
```

Disables the Always On availability group on the specified SmoServer object.

## PARAMETERS

### -Confirm

Prompts you for confirmation before running the cmdlet.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: ''
SupportsWildcards: false
Aliases:
- cf
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -ServerInstance

Specifies the SQL Server instance on which to disable the Always On availability group.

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

### -ServiceRestart

Specifies whether to restart the SQL Server service after disabling the Always On availability group.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -SmoServerObject

Specifies the SMO server object representing the SQL Server instance on which to disable the Always On availability group.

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

### -WhatIf

Runs the command in a mode that only reports what would happen without performing the actions.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: ''
SupportsWildcards: false
Aliases:
- wi
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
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

### System.Void



## NOTES



## RELATED LINKS



