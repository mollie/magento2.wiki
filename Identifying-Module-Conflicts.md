> ⚠️ **These docs are for version 2 of the Mollie extension for Magento® 2.**
> Are you using version 3? Then we recommend reading [Module Conflicts](https://github.com/mollie/magento2/blob/master/docs/en/TROUBLESHOOTING.md#module-conflicts) instead.


When troubleshooting issues where behavior differs between a clean Magento installation and a customized site, it’s often caused by third-party modules. To systematically identify the conflicting module, follow these steps:

1. **Prepare the Environment**
   * Ensure you have access to disable/enable modules.
   * Keep the Mollie module (or the module you are testing) active.

1. **Disable Non-Magento and Hyvä Modules**
   * `php bin/magento module:disable $(php bin/magento module:status |grep -vE 'Magento|Mollie|Hyva|List|None|^$')`
   * Disable all third-party (non-Magento) modules.
   * Confirm that only core Magento modules and the module under test are enabled.

1. **Test the Behavior**
   * Reproduce the issue.
   * If the problem no longer occurs, proceed to the next step.

1. **Enable Modules in Batches**
   * Re-enable a few (e.g., 3–5) third-party modules at a time.
   * Test the behavior after each batch.
   * If the problem does not appear, enable the next batch.

1. **Narrow Down the Conflict**
   * When the issue reappears after enabling a batch, disable the last enabled batch.
   * Re-enable the modules one by one to identify the specific module causing the conflict.

1. **Document Your Findings**
   * Once the conflicting module is identified, note it down along with the observed behavior.
   * If necessary, reach out to the module developer for further support.

**Tip:**
Always clear cache and recompile (if necessary) after enabling or disabling modules to ensure changes are fully applied.