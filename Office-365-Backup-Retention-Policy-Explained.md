<h1><strong>Office 365 Backup Retention Policy Explained</strong></h1>
<p>Data backup and data retention are two most commonly used terms when working with Office 365. However, many times users confuse Office 365 backup retention as a single concept that simply defines the period for which Microsoft 365 data is retained.</p>
<p>In reality, the terms backup and retention have different purposes. Microsoft 365 retention policies describe how long the data will be retained before it is permanently deleted, as defined by the organizational retention policies. It helps organizations meet strict regulations, compliance, and audits by ensuring that the data is preserved for a specific time period.</p>
<p>Backup in Office 365 means creating separate copies of data to a safe and isolated location to allow businesses to restore data that was accidentally deleted or lost due to corruption or ransomware attacks.</p>
<h2>Why can't you treat retention as a replacement for backups?</h2>
<p>Here is why Office 365 backup and retention can't be considered to be the same concept:</p>
<h3>Infrastructure Risks</h3>
<p>Since retention is a part of Microsoft 365 practices to preserve data even after deletion, it is vulnerable to cyber threats like malware attacks, compromised accounts, etc. If any Office 365 data retention settings are changed or disabled, the ability of the organization to recover the data can be affected.</p>
<p>However, backups are stored in different locations, which means the data will be safe and accessible even if any catastrophe happens.</p>
<h3>Point-In-Time Recovery</h3>
<p>When you use Office 365 backup retention policy, it administers how data is retained and preserved after it has been modified or deleted. However, it doesn&rsquo;t save the historical recovery points required for point-in-time restoration. Retention will store only the corrupted version of the data rather than providing support to roll back to the clean state.</p>
<p>However, backups support point-in-time recovery of the environment to the previous recoverable state, depending upon the workload and recovery capabilities.</p>
<h3>Granular Restore</h3>
<p>Restoring after events like mass deletion or data theft using retention policies is complicated and can take days to weeks. However, backup provides a quick and comprehensive way to restore complete mailboxes, SharePoint sites, etc., in much less time.</p>
<h2>Comparison: Office 365 backup retention vs deleted item retention</h2>
<p>Here is a brief differentiation between backup retention and retention of deleted items in Office 365 ecosystem:</p>
<table>
<tbody>
<tr>
<td width="208">
<p><strong>Factors</strong></p>
</td>
<td width="208">
<p><strong>Office 365 Backup Retention</strong></p>
</td>
<td width="208">
<p><strong>Deleted Item Retention</strong></p>
</td>
</tr>
<tr>
<td width="208">
<p>Objective</p>
</td>
<td width="208">
<p>Recover easily after disasters, data corruption, or mass deletions</p>
</td>
<td width="208">
<p>Quick recovery of recently deleted items</p>
</td>
</tr>
<tr>
<td width="208">
<p>Data protection</p>
</td>
<td width="208">
<p>Provide long-term data protection</p>
</td>
<td width="208">
<p>Preserves data until the retention period is over</p>
</td>
</tr>
<tr>
<td width="208">
<p>Storage</p>
</td>
<td width="208">
<p>Independent storage, removable drives, and third-party vaults</p>
</td>
<td width="208">
<p>Stored in recycle bins or user mailboxes</p>
</td>
</tr>
<tr>
<td width="208">
<p>Retention window</p>
</td>
<td width="208">
<p>Unlimited or as decided by the admins/ user</p>
</td>
<td width="208">
<p>14 days, which is extendable up to 30 more days.</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2>How Microsoft 365 Backup Retention Works?</h2>
<p>Here is how the backup retention works in Office 365:</p>
<h3>Create Recovery Points</h3>
<p>Microsoft 365 backup creates recovery points every 10 minutes automatically for workloads such as Exchange Online, SharePoint, and OneDrive once you enable the protection policy. This will make your data recoverable for up to one year.</p>
<h3>Set Backup Retention Window</h3>
<p>Admins in Microsoft 365 can set up the retention window for preserving the data within the tenant. It will specify the duration for which the backed up copied will be saved and made available for recovery before being permanently deleted.</p>
<h3>Recovery Point Frequency</h3>
<p>Microsoft provides a different recovery point frequency to <a href="https://learn.microsoft.com/en-us/microsoft-365/backup/backup-restore-data?view=o365-worldwide&amp;tabs=onedrive">restore data in Microsoft 365 backup</a> for each component, including Exchange Online, SharePoint, and OneDrive. This frequency defines the span between the latest healthy state backup and the corrupted state of the tenant.</p>
<p>The frequency for each protected service is mentioned in the table below:</p>
<table>
<tbody>
<tr>
<td width="222">
<p><strong>Service</strong></p>
</td>
<td width="194">
<p><strong>For 14 days (recent)</strong></p>
</td>
<td width="208">
<p><strong>For past 15 to 365 days (old)</strong></p>
</td>
</tr>
<tr>
<td width="222">
<p>Mail, contacts, calendars, tasks, etc. (Exchange Online)</p>
</td>
<td width="194">
<p>10 minutes</p>
</td>
<td width="208">
<p>10 minutes</p>
</td>
</tr>
<tr>
<td width="222">
<p>Full OneDrive account and SharePoint site restore</p>
</td>
<td width="194">
<p>10 minutes</p>
</td>
<td width="208">
<p>1 week</p>
</td>
</tr>
<tr>
<td width="222">
<p>Granular files and folders of OneDrive + SharePoint</p>
</td>
<td width="194">
<p>Daily (roughly)</p>
</td>
<td width="208">
<p>1 Week</p>
</td>
</tr>
</tbody>
</table>
<h3>Backup Retention Expiration</h3>
<p>The retention period for the backup can be configured to 3 months, 6 months, 1 year, or 2 years. Once the recovery point surpasses the recovery window, the data becomes available for permanent deletion.</p>
<h2>Common Office 365 Backup Retention Mistakes</h2>
<p>Some common mistakes include:</p>
<ol>
<li>Thinking that the Office 365 backup retention policy is the same as the backup.</li>
<li>Assuming that Microsoft 365 data protection provides backup for an indefinite period.</li>
<li>Relying solely on deleted items folder and Recycle Bin rather than creating a backup strategy.</li>
<li>Skipping backup testing is a common mistake that can affect the consistency of data restores.</li>
<li>Neglecting timely review of the retention policy might lead to incompatibility in matching the objectives.</li>
</ol>
<h2>Bottom line</h2>
<p>Organizations need to clearly define their Microsoft 365 backup retention policy to restore data after accidental deletions, ransomware attacks, and other situations. However, it is also equally important to distinguish between retention policies, backup strategies, and deleted item recovery processes.</p>
<p>Using a professional <strong><a href="https://www.nucleustechnologies.com/office-365-backup/">Office 365 backup software</a></strong> based on your objectives and compliance requirements provides additional backup, storage, retention, and recovery options. It will also allow you to schedule recurring backup jobs to plan backups as per your availability.</p>