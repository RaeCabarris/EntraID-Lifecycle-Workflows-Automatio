# EntraID-Lifecycle-Workflows-Automatio
Joiner/Leaver Workflows 
{
    "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#identityGovernance/lifecycleWorkflows/workflows/$entity",
    "@microsoft.graph.tips": "Use $select to choose only the properties your app needs, as this can lead to performance improvements. For example: GET identityGovernance/lifecycleWorkflows/workflows('<guid>')?$select=deletedDateTime,id",
    "category": "joiner",
    "description": "Configure pre-hire tasks for onboarding employees before their first day",
    "displayName": "Joiner - Sales Department Onboarding ",
    "isEnabled": true,
    "isSchedulingEnabled": true,
    "lastModifiedDateTime": "2026-11-30T09:19:18.1299805Z",
    "targetSubjectType": "user",
    "createdDateTime": "2026-11-30T09:11:28.6398893Z",
    "deletedDateTime": null,
    "id": "bdc37780-1d8c-4393-9f56-182a2963680e",
    "nextScheduleRunDateTime": "2026-11-30T12:11:30Z",
    "version": 2,
    "executionConditions": {
        "@odata.type": "#microsoft.graph.identityGovernance.triggerAndScopeBasedConditions",
        "scope": {
            "@odata.type": "#microsoft.graph.identityGovernance.ruleBasedSubjectSet",
            "rule": "(department eq 'Sales')"
        },
        "trigger": {
            "@odata.type": "#microsoft.graph.identityGovernance.timeBasedAttributeTriggerV2",
            "attribute": "employeeHireDate",
            "operator": {
                "@odata.type": "#microsoft.graph.identityGovernance.operatorEqualTo",
                "eventTiming": "before",
                "offsetInDays": 7
            }
        }
    },
    "quarantineDetails": {
        "quarantinedDateTime": null,
        "quarantineType": "notQuarantined",
        "quarantineReason": null
    },
    "settings": {
        "quarantineConfiguration": {
            "matchMode": "any",
            "conditions": []
        }
    },
    "lastModifiedBy": {
        "id": "7be1012f-536d-4b63-8ce5-9e1ba8ac4d9e"
    },
    "tasks@odata.context": "https://graph.microsoft.com/v1.0/$metadata#identityGovernance/lifecycleWorkflows/workflows('bdc37780-1d8c-4393-9f56-182a2963680e')/tasks",
    "tasks": [
        {
            "category": "joiner",
            "continueOnError": true,
            "description": "Generate Temporary Access Pass and send via email to user's manager",
            "displayName": "Generate TAP and Send Email",
            "executionSequence": 1,
            "id": "ae62ea71-ec7d-429b-a7f3-0a27f7a9f829",
            "isEnabled": true,
            "taskDefinitionId": "1b555e50-7f65-41d5-b514-5894a026d10d",
            "arguments": [
                {
                    "name": "tapLifetimeMinutes",
                    "value": "60"
                },
                {
                    "name": "tapIsUsableOnce",
                    "value": "false"
                },
                {
                    "name": "to",
                    "value": "Manager"
                }
            ]
        },
        {
            "category": "joiner,leaver,mover",
            "continueOnError": false,
            "description": "Add user to selected groups",
            "displayName": "Add user to groups",
            "executionSequence": 2,
            "id": "6b9b1c68-98e4-4c54-9f7b-f544cb1121c0",
            "isEnabled": true,
            "taskDefinitionId": "22085229-5809-45e8-97fd-270d28d66910",
            "arguments": [
                {
                    "name": "groupID",
                    "value": "c82de028-7419-404d-90c7-f5603bc322c3,7ad318f1-9ac0-4c62-954e-28e20186dc13"
                }
            ]
        }
    ],
    "administrationScopeTargets": [],
    "createdBy": {
        "id": "7be1012f-536d-4b63-8ce5-9e1ba8ac4d9e"
    }
}
