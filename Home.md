## Table of Contents

* [Description](#Description)
* [Pre Configuration](#Pre-Configuration)
* [Post Configuration](#Post-Configuration)
* [Limitations](#Limitations)
* [Error Messages](#Errors)
* [Revision History](#Revision-History)

<a name="Description"></a>
## Description
The sample consists of three tasks and a mappView sample page. The task FileExplorer handles the files and folder operations as well as the navigation. The two additional helper tasks USBdevice and NETdevice allow the connection of USB sticks and network devices. The USBdevice tasks auto detects and mounts connected USB sticks. The sample page shows all available functions and can be used as a starting point. The following functions are currently supported.

* Copy one or all files or folders
* Delete one or all files or folders
* Create a new folder
* Rename file or folder
* Download files and folders
* Upload files
* View files

When uploading or copying a single file that exists on the target an additional message box will ask if the file should be overwritten. However, the copyall command will overwrite all existing files without asking. The upload and download functions have their limits and are meant from small file sizes. Since the upload and download buffer is taken from the PLC memory larger files are only possible when enough memory is available.

The task uses a variable structure to communicate with the outside world that can also be used to interact with other tasks. Since there are two sides in the file explorer most data exists twice. The structure looks as follows:

<table>
  <tr>
    <td width=100>Level 1</td>
    <td>Level 2</td>
    <td>Level Description</td>
  </tr>
  <tr style="font-weight:bold">
    <th>CMD</th>
    <td colspan="3">Used to trigger commands like copy, delete, create, ... A command is triggered by setting it to true, when the command is finished the task will reset the command. This indicates that the command is finished. Do not change any parameters or set another command until the previous command is finished.</td>
  </tr>
  <tr>
   <td></td>
   <td>refresh</td>
   <td colspan="3">Read files and folder information</td>
  </tr>
  <tr>
   <td></td>
   <td>dir_change</td>
   <td colspan="3">Change to the folder name stored in PAR->dir_name</td>
  </tr>
   <tr>
   <td></td>
   <td>dir_create</td>
   <td colspan="3">Create new folder</td>
  </tr>
   <tr>
   <td></td>
   <td>copy</td>
   <td colspan="3">Copy selected file or folder</td>
  </tr>
   <tr>
   <td></td>
   <td>copyall</td>
   <td colspan="3">Copy all files and folders. The command will overwrite all existing files on the target.</td>
  </tr>
   <tr>
   <td></td>
   <td>delete</td>
   <td colspan="3">Delete file or folder</td>
  </tr>
   <tr>
   <td></td>
   <td>rename</td>
   <td colspan="3">Rename a file or folder</td>
  </tr>
   <tr>
   <td></td>
   <td>download</td>
   <td colspan="3">Download a file or folder</td>
  </tr>
   <tr>
   <td></td>
   <td>upload</td>
   <td colspan="3">Upload a filer</td>
  </tr>
    <th> PAR </th>
    <td colspan="3">Parameters like item filter, directory path, ...</td>
  </tr>
   <tr>
   <td></td>
   <td>device_active</td>
   <td colspan="3">Active device name</td>
  </tr>
   <tr>
   <td></td>
   <td>device_list</td>
   <td colspan="3">List of all available devices name that can be used, see constant definition below</td>
  </tr>
   <tr>
   <td></td>
   <td>item_filter</td>
   <td colspan="3">Only files and folders that fit this pattern will be listed</td>
  </tr>
    <tr>
   <td></td>
   <td>new_name</td>
   <td colspan="3">Use with command rename and directory create</td>
  </tr>
    <tr>
   <td></td>
   <td>dir_path</td>
   <td colspan="3">Complete folder path</td>
  </tr>	
  <tr>
    <th> DAT </th>
    <td colspan="3">File and folder information</td>
  </tr>  
  <tr>
   <td></td>
   <td>item_list</td>
   <td colspan="3">List of files and folders</td>
  </tr>
  <tr>
   <td></td>
   <td>item_size</td>
   <td colspan="3">File size</td>
  </tr>
  <tr>
   <td></td>
   <td>item_num</td>
   <td colspan="3">Number of files and folders</td>
  </tr>    
  <tr>
  <tr>
   <td></td>
   <td>device_free</td>
   <td colspan="3">Free memory on device</td>
  </tr>    
  <tr>
  <tr>
   <td></td>
   <td>device_mem</td>
   <td colspan="3">Total memory on device</td>
  </tr>    
  <tr>
    <th> VIS </th>
    <td colspan="3">Data specific for the visualization.</td>
  </tr>       
  <tr>
   <td></td>
   <td>item_selected</td>
   <td colspan="3">File or folder that is selected in mappView</td>
  </tr>
  <tr>
   <td></td>
   <td>enable_button_set_1</td>
   <td colspan="3">Enables/Disables the buttons where at least on entry is required like copy, delete or view</td>
  </tr>
  <tr>
   <td></td>
   <td>enable_button_set_2</td>
   <td colspan="3">Enables/Disables the buttons like refresh or create directory</td>
  </tr>
  <tr>
   <td></td>
   <td>view_file_path</td>
   <td colspan="3">Full path for web widget to view file</td>
  </tr>
  <tr>
   <td></td>
   <td>view_file</td>
   <td colspan="3">Opens the fly out window to view a file</td>
  </tr>
  <tr>
   <td></td>
   <td>download_file_url</td>
   <td colspan="3">File upload and download url</td>
  </tr>
  <tr>
   <td></td>
   <td>upload_overwrite_request</td>
   <td colspan="3">Show message box to overwrite file</td>
  </tr>
 <tr>
   <td></td>
   <td>upload_overwrite_response</td>
   <td colspan="3">Response from message box overwrite file</td>
  </tr>
 <tr>
   <td></td>
   <td>upload_overwrite_response</td>
   <td colspan="3">Response from message box overwrite file</td>
  </tr>
  <tr>
   <td></td>
   <td>reload_upload</td>
   <td colspan="3">Reload upload button</td>
  </tr>
  <tr>
   <td></td>
   <td>device_list</td>
   <td colspan="3">Same information as PAR->device_list but formatted for mappView</td>
  </tr>
 <tr>
   <td></td>
   <td>double_click_event</td>
   <td colspan="3">Helper variable to detect double click on item list</td>
  </tr>
  <tr>
   <td></td>
   <td>device_list</td>
   <td colspan="3">Same information as PAR->device_list but formatted for mappView</td>
  </tr>
   <tr>
    <th> ERR </th>
    <td colspan="3">Information about errors</td>
  </tr>
   <tr>
   <td></td>
   <td>no</td>
   <td colspan="3">Error number</td>
  </tr>
  <tr>
   <td></td>
   <td>state</td>
   <td colspan="3">State where the error occurred</td>
  </tr>
   <tr>
    <th> status_no </th>
    <td colspan="3">Shows the status as number</td>
  </tr>
   <tr>
    <th> status_text </th>
    <td colspan="3">Shows the status as text</td>
  </tr>
</table>

<a name="Pre-Configuration"></a>
## Pre-Configuration
The sample can be pre-configured through the following constants located in 
mappFileExplorer->ExplorerVariables.var

| Constant | Default | Text |
|---|---|---|
| EXPL_DIR_PATH_LENGTH | 200 | Maximum length for the complete path |
| EXPL_LIST_NUM | 100 | Maximum number if files and folders that can be listed |
| EXPL_ITEM_LENGTH | 50 | Maximum length for a file or folder name |
| EXPL_SIZE_LENGTH | 15 | Maximum length for the file size information |
| EXPL_UPLOAD_DOWNLOAD_SIZE | 500000 | Maximum size of files that can be uploaded or downloaded. Keep in mind that this amount will be take away from the PLC memory, increase with care! |
| EXPL_DEVICE_LIST | USER,SYSTEM,<br/>USB_DEVICE,NET_DEVICE | List if predefined devices |
| EXPL_VIEW_FILTER | csv, xml, bmp, jpg, txt | File extensions that can be used with the view command. The filter is case sensitive. |

<a name="Post-Configuration"></a>
## Configuration at runtime

<img align="right" src="https://github.com/stephan1827/mappView-File-Explorer/blob/master/Logical/mappView/Resources/Media/screenshot_cfg.png" alt="" width="400"/>

The following settings can be changed during runtime for USB and network connection. For details about the network settings see the Automation Help (6bc04f87-a564-42fe-be38-060045eb83d6).
<br/><br/>

<a name="Limitations"></a>
## Limitations
* The sample is not multi client capable.
* The network needs up to two minutes to time out if the share is not available. This time must also be considered when the server address is corrected. Even in this case it can take a few minutes to connect to the correct server.
* Device memory information does not work on network devices.
* USB, network connection and some other features do not work when the target is in simulation mode.
* Memory information at the moment only shows total memory correct below 4GB.
<br/><br/><br/>

<a name="Errors"></a>
## Error messages
The sample generates the following list of error messages. All other error numbers are generated from included libraries that can be found in the Automation Studio help.

| No | Constant | Text | Solution
|---|---|---|---|
| 50000 | ERR_EMPTY_ITEM | Selected item name is empty |  |
| 50001 | ERR_INVALID_ITEM_NAME | This is not a valid item name |  |
| 50010 | ERR_DEVICE_UNDEFINED | Device is not defined |  |
| 50100 | ERR_MAX_FILES_REACHED | Maximum number of files reached | Increase value of ITEM_LIST_NUN |
| 50200 | ERR_NAME_EXCEEDS_MAX | File name exceeds maximum length | Increase value of MAX_ITEM_SIZE |
| 50201 | ERR_DIR_EXCEEDS_MAX | Directory name exceeds maximum length | Increase value of MAX_ITEM_SIZE |
| 50202 | ERR_PATH_EXCEEDS_MAX | Directory path exceeds maximum length| Increase value of DIR_PATH_SIZE |
| 50203 | ERR_PATH_CRITICAL | Directory path critical error | Increase value of DIR_PATH_SIZE |	
| 50204 | ERR_PATH_RECURSIVE| Can not copy directory into itself | Choose another directory |	
| 50300 | ERR_MEM_ALLOC | Memory allocation for file upload and download failed | |	
| 50310 | ERR_MEM_DOWNLOAD | Size of download file exceeds maximum | Increase value of REC_UPLOAD_DOWNLOAD_SIZE |	
| 50320 | ERR_TIMEOUT_DOWNLOAD | Download response timed out | This error occurs with Microsoft Edge and Internet Explorer. Use Chrome or Firefox instead |	
| 50331 | ERR_DIR_DOWNLOAD_INVALID| This is not a valid directory for downloading | |	
| 50400 | ERR_SIZE_NAME_UPLOAD | Can not find filename in upload response | Create an issue and attach file |	
| 50401 | ERR_POS_NAME_UPLOAD | Can not determine end of filename in upload response | Create an issue and attach file |	
| 50402 | ERR_LEN_NAME_UPLOAD | Filename is too long in upload response | Reduce file name to 100 characters |	
| 50403 | ERR_POS_DATA_UPLOAD | Can not find data in upload response | Create an issue and attach file |	
| 50404 | ERR_SIZE_DATA_UPLOAD | Can not determine end of data in upload response | Create an issue and attach file |	
| 50410 | ERR_MEM_UPLOAD | Size of upload file exceeds maximum size | Increase constant EXPL_UPLOAD_DOWNLOAD_SIZE |	

<a name="Revision-History"></a>
## Revision History

#### Version 1.8
- Update to Automation Studio AS 4.9 and runtime D4.90
- Revert fix from build 1.7 since bug in AsHTTP is fixed in D4.90

#### Version 1.7
- Fixed data start offset in upload was not correct
- Fixed upload file name can exceed EXPL_ITEM_LENGTH
- Fixed upload crashing CPU when it exceeds EXPL_UPLOAD_DOWNLOAD_SIZE

#### Version 1.6
- Fixed reset button was disabled for network and USB
- Fixed network root directory is showing all as directories
- Fixed copy directory does not report error
- Added ping OK button to network share configuration page
- Network can now be disconnected with the Reset / Abort button

#### Version 1.5
- Update USB helper task
- Update NET helper task
- Prevent user from copying directories recursively

#### Version 1.4
- Added support for folder download
- Renamed status to status_text and added status_no to show busy state and error numbers

#### Version 1.3
- Code cleanup
- UI Tweaks
- Added file device memory information
- Added current directory entry to be compatible with network shares
- Change from static IP to DHCP
- Fixed filter text field and button is disabled when no files are visible
- Fixed file size calculation
- Fixed ReplaceString function call
- Fixed error is not showing up in wait state
- Fixed dir read and file write error is not reported

#### Version 1.2
- Fixed download not working when downloading the same file again
- Fixed upload not working with large files > 1 MB

#### Version 1.1
- Fixed file open click event
- Added support multiple USB sticks
- Added message box when uploading or copying file that exists on target
- Fixed button rename is not disabled when command is running

#### Version 1.0
- Added support for file download over mappView
- Added support for file upload over mappView
- Code cleanup

#### Version 0.9
- Added function to view files by double click or command

#### Version 0.8
- Added function for generating list box data provider
- Fixed typos, cleaned up binding file
- Created individual packages for NET and USB
- Fixed enable/disable
- Added message box before deleting an item

#### Version 0.7
- New function rename file or folder
- Fixed memory leak when last entry in list is used
- Code optimizations

#### Version 0.6
- Changed upper limit of USB polling interval
- Removed obsolete error numbers
- Replaced error numbers with constants
- Removed obsolete variables
- Fixed old_filter variable size
- Fixed file size added to file name
- Disable file device and filter during operation

#### Version 0.5
- Main task ported to structure text
- Allow over sized names for files and folders
- Fixed variables types
- Applied python naming convention to all code

#### Version 0.2
- Added configuration for network connections
- Code cleanup

#### Version 0.1
First public release