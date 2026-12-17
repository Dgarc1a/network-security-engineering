# FortiGate — Creating and Reorganizing Groups in Sequence Grouping View

> **Category:** FortiGate / Policy Management 
> **Type:** Operational procedure / GUI-validated field experience 
> **Status:** Validated in the environment described in this record 
> **FortiOS version:** Not recorded during testing. Confirm the version before reproducing this procedure on other devices.

## 1. Purpose

Document how to create a new group in **Sequence Grouping View** and move a Firewall Policy that already belongs to another group into the new group.

The scenario involved the `liberar_smb` policy. It had been copied from an existing policy and therefore remained in the same group as the source policy. The goal was to create a separate group named `SMB_SERVICES` without renaming the original group.

## 2. Concept

Sequence Grouping View visually organizes Firewall Policies using sequence labels (`global-label`). Grouping follows a top-to-bottom order:

- A policy with a label starts a group.
- Subsequent policies without their own label appear under that group.
- A new label starts another group.
- A policy can be moved to another group using **Move to another sequence grouping**.

A sequence label is not a Firewall Policy or a service object. It is metadata used to organize the policy view.

## 3. Scenario

| Item | Initial state | Expected state |
|---|---|---|
| Original policy | Belongs to an existing group | Remains in the original group |
| Copied policy `liberar_smb` | Inherited the source policy's grouping | Belongs to `SMB_SERVICES` |
| `SMB_SERVICES` group | Does not exist yet | New group containing `liberar_smb` |
| Temporary policy | Does not exist | Used only to make group creation available, then removed |

## 4. GUI Procedure Validated in the Environment

The following steps record the sequence that worked in the tested environment. A temporary policy was used as the insertion point for the new grouping.

1. Open **Policy & Objects → Firewall Policy**.
2. Click **Create New** and create a temporary Firewall Policy. During the test, the new policy was inserted into the existing sequence/group.
3. Right-click the temporary policy to open its context menu.
4. Select **Insert sequence grouping** — this is a standalone option, not the **Insert → Above/Down** submenu. Create the `SMB_SERVICES` group.
5. Select the `liberar_smb` policy and open its context menu.
6. Choose **Move to another sequence grouping** and select `SMB_SERVICES`.
7. Confirm that `liberar_smb` appears in the new group.
8. Remove the temporary policy.
9. Refresh the page/view and confirm that `SMB_SERVICES` still exists and contains `liberar_smb`.

**Observed result:** after moving `liberar_smb` into the new group and removing the temporary policy, `SMB_SERVICES` remained in Sequence Grouping View with the SMB policy. The original group retained its original label.

## 5. Operational Considerations

- **Do not create a permissive temporary rule.** If the GUI allows it, keep the temporary policy disabled. Otherwise, ensure it cannot match production traffic and perform the change in a controlled manner; remove it as soon as the actual policy has been moved to the new group.
- Confirm the name and ID of both the temporary policy and the target policy before making changes.
- Before and after using **Move to another sequence grouping**, verify the effective policy order. The label organizes the view, but moving a policy may change its relative position in the policy evaluation sequence.
- Back up the configuration before making organizational changes on production devices and follow the applicable change-management process.
- Do not use **Rename sequence grouping** on the first policy of the original group unless the intention is to rename that group.

## 6. CLI Note: `global-label`

Fortinet documents the use of `global-label` on the policy that starts a grouping. Example:

```shell
config firewall policy
    edit <POLICY_ID>
        set global-label "SMB_SERVICES"
    next
end
```

**Warning:** applying `global-label` to the policy that starts an existing group changes that group's label/name. Before using the CLI, carefully identify the policy that will anchor the new group. Fortinet documentation also notes that `global-label` may not appear in `show` or `show full` command output, although it is present in the configuration backup.

For the scenario documented here, the GUI workflow using **Insert sequence grouping** and **Move to another sequence grouping** was preferred over directly changing the original group's label.

## 7. Final Validation Checklist

- [ ] The `SMB_SERVICES` group appears in Sequence Grouping View.
- [ ] The `liberar_smb` policy appears under `SMB_SERVICES`.
- [ ] The original policy remains in its previous group.
- [ ] The temporary policy has been removed.
- [ ] The new group remains after refreshing the page/view.
- [ ] Policy order and evaluation precedence have been reviewed.
- [ ] The configuration has been saved and, where applicable, backed up.

## 8. References

- Fortinet Community — [Technical Tip: Configure sequence grouping for firewall policies for 'Sequence Grouping View' view](https://community.fortinet.com/fortigate-3/technical-tip-configure-sequence-grouping-for-firewall-policies-for-sequence-grouping-view-view-119690). Explains top-to-bottom behavior, use of `global-label`, moving policies between groups, and inserting a new group.
- Fortinet Community — [Technical Tip: Renaming sequence grouping for firewall policies](https://community.fortinet.com/fortigate-3/technical-tip-renaming-sequence-grouping-for-firewall-policies-for-by-sequence-grouping-view-167818). Explains that the rename option is available on the first policy in a group.

---

**Provenance note:** the steps involving a temporary policy reflect the procedure tested and reported in my environment. Fortinet's public documentation describes inserting a new group by right-clicking the policy where the grouping should start; it does not specifically state that creating a temporary policy is required. Therefore, the temporary-policy technique is recorded as an observed workaround, not as a universal FortiOS requirement.
