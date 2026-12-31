# Troubleshooting Log
* This log shows different issues that came up with setting up, configuring, and carrying out this detection lab.
* These logs show how these problems were **diagnosed and solved**

<br><br>

## 1. Splunk Indexes Page was blank 📋

| **Symptom:** | In Splunk: Settings → Indexes loaded an empty page with 404 Error on it. |
| **Diagnosis:** | In Splunk: Settings → Indexes loaded an empty page with 404 Error on it. Browser console (`F12`) showed `TypeError: Object.hasOwn is not a function`. |
| **Cause:** | The default web browser (Microsoft Edge), was outdated for Splunk Enterprise's current UI. `Object.hasOwn` requires a newer version of a web browser. |
| **Fix:** | Installed Chrome and used Splunk through it. |

<br>

## 2. Low Disk Space in Windows 10 VM 💾

| **Symptom:** | Splunk paused indexing, which prevented searches from being carried out. |
| **Cause:** | There was only 2.8GB of storage left on `dir` in file directory. This is below Splunk's `minFreeSpace` limit, which is a safety buffer which causes Splunk to pause indexing/searching. |
| **Fix:** | Expanded the Windows 10 VM virtual disk in VMware from `40 GB` to `70 GB`, and extended the Windows partition to the new disk limit. |

<br>

## 3. `inputs.conf` Errors with Windows Event and Sysmon Logs 📁

| **Symptom:** | Splunk searches from Windows Event logs weren't being sent to `wineventlog` index. Searches also weren't picking up any traffic/events from Sysmon logs |
| **Diagnosis:** | Within `inputs.conf`, there was no `index=` lines, and there wasn't a Sysmon stanza |
| **Cause:** | Ignorance to properly setting up these Splunk Add-ons |
| **Fix:** | Added `index = wineventlog` to each stanza, and created new Powershell/Sysmon stanzas in `inputs.conf` |

<br>

## 4. Real-time Searches gave Small and Useless Counts for Detections ⏱️

| **Symptom:** | Searches set on real-time for the time range picker only outputted a handful of events that would cover only a few minutes |
| **Cause:** | Time range picker was on "All time (real-time)", which would only collect events that happen after the search (continous **real-time** search) |
| **Fix:** | Switched the time range picker to "Last 15 minutes", "Last 30 minutes", "Last 24 hours", etc. |

<br>

## 5. Search Outputted Empty Statistics (No Search results) ❌📊

| **Symptom:** | Statistics tab in Splunk Search showed nothing, while there were events within the events tab |
| **Cause:** | There were wrong field names within the search such as `Source_Address` or `Destination_Port`. Since Splunk doesn't give an error alert when wrong field names are used, it just returns empty results |
| **Fix:** | Ran `\| field summary` to find actual field names that are used within the Splunk Windows add-ons (`SourceAddress` & `DestPort`), and replaced original field names with those in the search |