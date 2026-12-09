---
title: tegrf
deprecated: false
hidden: true
metadata:
  robots: index
---
The Kubernetes cluster screen displays all clusters where Agents have been installed. It provides visibility into secured environments across different Kubernetes distributions (see the Support Matrix for details). Each listed cluster represents a monitored Kubernetes deployment protected by Akamai Guardicore Segmentation.

To view the Kubernetes Cluster screen, go to **Inventory**→**K8s Clusters**.

<img alt="Kubernetes clusters log." src="https://techdocs.akamai.com/segmentation/img/save_filter_k8s_clusters.png"/>

The Kubernetes cluster screen includes the following sections: **fields** that display key information for each cluster, **filters** to narrow the view by specific criteria, and **flags** that highlight important statuses or issues.

The Kubernetes Connections widget displays inbound and outbound traffic across Kubernetes clusters for the past 24 hours. It categorizes traffic as Allowed, Alerted, Blocked, or Not blocked.  
In multi-cluster environments, use the dropdown menu to view data for a specific cluster. Otherwise, the widget displays aggregated environmental data.

To view historical connection patterns, click the Trends icon. The overlay displays connection trends for the past 7 days.

Use the Date Picker to set a custom time range for analysis. Active cluster filters remain in effect.

### Enable cluster features

Click the three horizontal dots next to the cluster name to enable\\disable the following:

- **The cluster's mode** (enforcement, reveal, debug).

- **Cluster IPs in policy**- when enabled, external entities use the cluster’s node and load balancer IPs in policies involving Kubernetes due to NATed traffic.

- **Get diagnostics**- collect diagnostic information from the cluster.

- **Forget**- remove the cluster from the system.

### CSV

Click to export the displayed information in CSV format.

# Fields

<table>
<colgroup>
<col style="width: 34%" />
<col style="width: 65%" />
</colgroup>
<thead>
<tr>
<th><strong>Column</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Cluster Name</td>
<td>Indicates the name the user gives to the cluster when configuring
Kubernetes orchestration.</td>
</tr>
<tr>
<td>ID</td>
<td>Indicates the cluster ID. Hidden by default.</td>
</tr>
<tr>
<td>IP address</td>
<td>Indicates the IP addresses associated with the Kubernetes
cluster.</td>
</tr>
<tr>
<td>Version</td>
<td>Indicates the Kubernetes version of the cluster.</td>
</tr>
<tr>
<td>Cluster CNI</td>
<td>Indicates the CNI plugin used by the Kubernetes cluster to manage
pod networking.</td>
</tr>
<tr>
<td>Cluster protection</td>
<td>Displays the enforcement status of namespaces in the cluster. Hover
over the widget to view the counts and percentages of namespaces in
Enforcing and Not Enforcing states.</td>
</tr>
<tr>
<td>Orchestration</td>
<td>Indicates the platform or tool used to manage and deploy the
Kubernetes cluster.</td>
</tr>
<tr>
<td>Modules</td>
<td>Displays the modules currently enabled on the cluster (e.g., Reveal,
Enforcement).</td>
</tr>
<tr>
<td>Used In Policy</td>
<td>Click <strong>Rules</strong> to view the policy rules associated
with the cluster.</td>
</tr>
<tr>
<td>Flags</td>
<td>Indicates warnings, alerts, and other notifications regarding the
Agent’s functionality. Refer to the table below for a list of flags and
their meanings</td>
</tr>
<tr>
<td>Comments</td>
<td>Click the comment icon to add or edit comments.</td>
</tr>
<tr>
<td>First Seen</td>
<td>Presents the time the cluster was first seen in Centra. Hidden by
default.</td>
</tr>
</tbody>
</table>

# Filters

<table>
<colgroup>
<col style="width: 34%" />
<col style="width: 65%" />
</colgroup>
<thead>
<tr>
<th><strong>Filter name</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Flags</td>
<td>Filter clusters by specific flags.</td>
</tr>
<tr>
<td>Alerts</td>
<td>Filter clusters by the presence and severity of alerts concerning
agent performance, connectivity, or policy enforcement.</td>
</tr>
<tr>
<td>Type</td>
<td>Filter clusters by cluster type or deployment environment.</td>
</tr>
<tr>
<td>CNI</td>
<td>Filter clusters by the Container Network Interface (CNI) plugin they
use.</td>
</tr>
<tr>
<td>Aggregators</td>
<td>Filter clusters by aggregator.</td>
</tr>
<tr>
<td>Agents</td>
<td>Filter clusters by agent.</td>
</tr>
<tr>
<td>Used in policy</td>
<td>Filter clusters by whether segmentation policies reference
them.</td>
</tr>
</tbody>
</table>

# Saved filters

You can save filters and apply them again later. Click **Save Filters** to find an existing saved filter or create a new one.

## Applying a saved filter

1. Click **Save Filters**.

2. Search for the saved filter or select it from the list.

A lock icon marks private saved filters, and a globe icon marks public saved filters.

<br />

<p align="center">
  <img alt="Apply saved filter." src="https://techdocs.akamai.com/segmentation/img/saved_filters_dropdown_new.png" width="200"/>
</p>

## Creating a saved filter

1. Click **Save Filters**.

2. Click **+ Save filters**.

3. In the **Enter a filter set name** field, enter a name.

4. Under **Filter set visibility**, select one of the following:

a. **Private:** Only you can see the saved filter.

b. **Public:** Any user can see the saved filter.

5. Click **Save**.

<p align="center">
  <img alt="Save new filter." src="https://techdocs.akamai.com/segmentation/img/save_filter_save_new_filter.png" width="200"/>
</p>

Guardicore now filters the information according to the selected saved filter.

## Clearing filters

To exit a saved filter and see the unfiltered information, add any filter. The **Clear** option then appears. Click **Clear**.

# Flags

<table>
<colgroup>
<col style="width: 40%" />
<col style="width: 59%" />
</colgroup>
<thead>
<tr>
<th><strong>Flag</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Outdated policy</td>
<td>Indicates a discrepancy between the latest configured policy version and the version reported by the Agent. Causes included the following:<br />
- The Network policy agent (NPA) reported an error.<br />
- Connectivity or permission issue with the cluster or policy agent.<br />
- Agent failed to derive policy because of too many rules.<br />
- Agent failed to derive policy with a rule with too many entities.<br />
- Cannot enforce because of agent limitations due to Not rules.<br />
- Cannot enforce because of agent limitations due to Identity Rules.<br />
- Cannot enforce because of agent limitations due to DNS Rules.<br />
- Agent failed to receive policy due to internal issue.</td>
</tr>
<tr>
<td>Enforcement agent not supported</td>
<td>The installed version of the Network Policy Agent is not supported.</td>
</tr>
<tr>
<td>Orchestration Error</td>
<td>The orchestration reported one of the following errors:<br />
- Initializing<br />
- Connection error<br />
- No_data</td>
</tr>
<tr>
<td>Admission webhook error</td>
<td>The admission controller webhook pod encountered a problem.</td>
</tr>
<tr>
<td>Outdated Configuration</td>
<td>There is a discrepancy between the management and the on-premise Guardicore components.</td>
</tr>
<tr>
<td>The Enforcement module reported an error or might be offline</td>
<td>Reveal Module Error \ Reveal Offline The Reveal module reported an error or might be offline.</td>
</tr>
<tr>
<td>Enforcement module missing</td>
<td>The Enforcement module was not installed. Please install it if enforcement is required.</td>
</tr>
<tr>
<td>Reveal Module Missing</td>
<td>The Reveal module was not installed. This module is mandatory for the system functionality. Please install it.</td>
</tr>
<tr>
<td>Partial Reveal Reported</td>
<td>Agent failed to communicate with Kubernetes API server.</td>
</tr>
</tbody>
</table>