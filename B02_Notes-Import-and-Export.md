# Notes Import & Export | 笔记导入与导出

NoteWizard 提供完整的笔记 **备份、导入与导出** 功能，确保您的数据始终 **可控、可迁移、可长期保存**。  

NoteWizard provides comprehensive **backup, import, and export** capabilities to ensure that your data remains **under your control, portable, and safely preserved long-term**.

> **重要提示 | Important Reminder**  
> 请务必使用软件内建的导入与导出功能进行数据迁移或备份。  
> 避免手动复制或备份笔记存储路径中的文件，以确保数据完整性与安全性。  
>
> Always use the built-in **Import and Export** features when migrating or backing up data.  
> Avoid manually copying files from the note storage directory to prevent data corruption or inconsistencies.

---

# Overview | 概述

NoteWizard 采用 **Local-first（本地优先）** 的数据策略，所有笔记默认仅存储在本地设备中。  

因此，**导入、导出与备份** 是确保数据安全与设备迁移的重要机制。

NoteWizard follows a **local-first** data strategy, meaning all notes are stored locally on your device by default.

As a result, **import, export, and backup** features play a key role in ensuring data safety and long-term portability.

---

# Supported Formats | 支持的格式

## Markdown (.md)

- 标准 Markdown 文档格式  
- 兼容主流 Markdown 编辑器与工具  
- 适合单篇笔记导入、导出或跨工具迁移  

The Markdown format:

- Standard Markdown format  
- Compatible with most editors and tools  
- Ideal for exporting individual notes or migrating to other applications

---

## NoteWizard Package (.nwp)

- NoteWizard 专有数据包格式  
- 包含完整笔记内容、结构信息与元数据  
- 适用于完整备份或设备迁移  

The NoteWizard Package format:

- NoteWizard proprietary `.nwp` format  
- Contains full note content, structure, and metadata  
- Recommended for complete backup or device migration

---

# Import Notes | 导入笔记

## Import Markdown | 导入 Markdown

### 导入步骤

1. 选择 **文件 → 打开**
2. 选择 `.md` 文件
3. 文件内容将加载到编辑器中

### Import Steps

1. Select **File → Open**
2. Choose a `.md` file
3. The file content will be loaded into the editor

---

## Import NoteWizard Package | 导入 NoteWizard 数据包

- 通过 **文件菜单** 导入 `.nwp` 文件  
- 导入后将恢复完整的笔记结构与内容  

Importing a `.nwp` file restores the complete dataset, including **notes, structure, and metadata**.

---

# Export Notes | 导出笔记

### 导出步骤

1. 选择 **文件 → 导出**
2. 选择导出格式
3. 指定保存位置并完成导出

### Export Steps

1. Select **File → Export**
2. Choose an export format
3. Select a destination and complete the export

---

## Export Formats | 导出格式说明

### Markdown (.md)

标准 Markdown 格式，方便在其他编辑器中使用或进行版本控制。

Standard Markdown format suitable for other editors or version control systems.

---

### NoteWizard Package (.nwp)

NoteWizard 专有备份格式，包含所有笔记内容、结构及元数据。  
适用于 **完整备份或设备迁移**。

Proprietary backup format containing all notes, structure, and metadata.  
Ideal for **full backup or device migration**.

---

# Encryption & Export | 加密与导出

当笔记启用 **本地加密** 后：

- 导出加密数据 **必须提供正确的恢复密钥（Recovery Key）**
- 未授权或缺少密钥时，无法导出或访问加密内容

如果因 **系统重装、配置丢失或数据异常** 导致无法解密笔记，可使用 **紧急恢复模式**： 

🔗 [紧急恢复模式](https://github.com/jetyu/NoteWizard/wiki/B04_Emergency-Recovery-Mode) 

When **local encryption** is enabled:

- Exporting encrypted notes **requires the correct Recovery Key**
- Encrypted content cannot be exported or accessed without proper credentials

If your notes cannot be decrypted due to ** system reinstallation, configuration loss **, you can use **Emergency Recovery Mode**.  

🔗 [Emergency Recovery Mode](https://github.com/jetyu/NoteWizard/wiki/B04_Emergency-Recovery-Mode)