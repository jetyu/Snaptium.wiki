# Import & Export | 导入导出

NoteWizard 支持完整的笔记迁移、备份、导入与导出功能，确保您的数据始终可控、可迁移、可长期保存。  
NoteWizard provides complete backup, restore, import, and export capabilities to keep your data fully under your control.

**重要提示**：请务必使用软件内建的导入与导出功能，避免手动备份笔记路径数据，以确保数据的完整性与安全性。  
**Important Reminder**: Please make sure to use the software’s import and export functions. Avoid manually backing up note path data to ensure data integrity and security.

---

## Overview | 总览

NoteWizard 采用 **本地优先（Local-first）** 的数据策略，所有笔记默认仅存储在本地设备上。  
因此，备份、导入与导出是保障数据安全和可迁移性的核心功能。

NoteWizard follows a **local-first** data strategy, where all notes are stored locally by default.  
Backup, import, and export features are essential for data safety and long-term accessibility.

---

## Supported Formats | 支持的格式

### Markdown (.md)

- 标准 Markdown 格式  
- 兼容主流编辑器与工具  
- 适合单篇笔记导入导出与跨工具使用  
 
The Markdown format:  

- Standard Markdown format
- Compatible with most editors and tools  
- Ideal for single-note export or cross-tool migration

---

### NoteWizard Package (.nwp)

- NoteWizard 专有的数据包格式  
- 包含所有笔记内容、结构信息与元数据  
- 适合完整备份与设备间迁移  

The NoteWizard Package format:

- NoteWizard Proprietary `.nwp` format  
- Contains all notes, structure, and metadata  
- Recommended for full backup and device migration

---

## Import Notes | 导入笔记

### Import Markdown | 导入 Markdown

#### 导入步骤  

* 选择 **文件 → 打开** 
* 选择 `.md` 文件  
* 文件内容将加载到编辑器中
    
#### Import Steps  
* Select **File → Open**
* Choose a `.md` file  
* The content will be loaded into the editor
---

### Import NoteWizard Package | 导入 NoteWizard 数据包

- 通过文件菜单选择导入 `.nwp` 文件  
- 导入后将恢复完整的笔记结构与内容  

Importing a `.nwp` file restores the full dataset, including structure and metadata.

---

## Export Notes | 导出笔记

### 导出步骤

1. 选择 **文件 → 导出**
2. 选择导出格式  
3. 指定保存位置并完成导出  

### Export Steps  

1. Select **File → Export**
2. Choose an export format  
3. Select a destination and complete the export

---

### Export Formats | 导出格式说明

- **Markdown (.md)**  
  标准 Markdown 格式，方便在其他编辑器中使用或进行版本控制。  

  Standard Markdown format for use in other editors or version control systems.

- **NoteWizard Package (.nwp)**  
  专有备份包格式，包含所有元数据和层级结构，适合完整备份与设备迁移。  

  Proprietary backup format containing full metadata and structure, ideal for migration.

---

## Encryption & Export | 加密与导出说明

- 当笔记启用本地加密后，导出加密数据 **必须提供正确的恢复密钥（Recovery Key）**  
- 未授权或缺少密钥的情况下，无法导出或读取加密内容  

When local encryption is enabled:

- Exporting encrypted notes **requires the correct Recovery Key**  
- Encrypted content cannot be exported or accessed without proper credentials

---

## Emergency Recovery Mode | 紧急恢复模式

在以下情况下，可能会出现加密笔记无法解密或导出的问题： 

- 重装操作系统  
- 误删除本地应用数据目录  
- 系统缓存或配置被清理  

_此时，请使用紧急恢复模式！_

In certain situations, encrypted notes may become inaccessible, such as:  

- Operating system reinstallation  
- Accidental deletion of local application data  
- System cache or configuration cleanup

_Please Use Emergency Recovery Mode!_

---

### Emergency Recovery Mode Description | 紧急恢复模式说明  

在 **已保存恢复密钥（Recovery Key）** 的前提下，可通过以下方式进行紧急恢复。 

This method requires that you have **previously saved your Recovery Key**.  

#### 恢复前提  
- 已保存最新的恢复密钥  
- 已备份笔记路径内的所有数据(NoteWizard文件夹)  

#### 恢复步骤  
 
1. 以Windows系统为例，打开笔记存储路径，找到meta.json文件：  
   `C:\Users\<用户名>\Documents\NoteWizard\meta.json`

2. 使用文本编辑器编辑该文件，新增字段：  
   `"tempRecoveryKey": "XXXX-XXXX-XXXX-XXXX-XXXX"`  

   `XXXX-XXXX-XXXX-XXXX-XXXX` 替换为您保存的恢复密钥。 

3. 保存文件并重启 NoteWizard  

应用将使用该 **临时恢复密钥** 尝试完成解密。 **重启后该字段会被删除。** 

#### Prerequisites for Restoration
- The latest recovery key has been saved
- Data within the note path has been backed up(NoteWizard Folder)

#### Recovery Steps

1. Taking Windows as an example, open note storage path,and the meta.json file:  

   `C:\Users\<username>\Documents\NoteWizard\meta.json`

2. Edit the file using a text editor and add the following field:  

   `"tempRecoveryKey": "XXXX-XXXX-XXXX-XXXX-XXXX"`

3. Save the file and restart NoteWizard.  

   The application will use this **temporary recovery key** to attempt decryption. **This field will be deleted after restarting.**

---

#### meta.json Example | 示例

```json
{
  "workspaceId": "15bd8fc0-f360-4d8a-8ee4-f70ce645c2c3",
  "version": 1,
  "createdAt": 1768483861965,
  "lastOpenedAt": 1768483861965,
  `"tempRecoveryKey": "XXXX-XXXX-XXXX-XXXX-XXXX",`  
  "encrypted": true
}
