# Backup & Restore | 备份与恢复

NoteWizard 支持完整的笔记迁移、备份与导入导出功能，确保您的数据始终可控、可迁移、可长期保存。  
NoteWizard provides complete backup, restore, import, and export capabilities to keep your data fully under your control.

---

## Overview | 总览

NoteWizard 采用 **本地优先（Local-first）** 的数据策略，所有笔记默认仅存储在本地设备上。  
因此，备份与导出是保障数据安全和可迁移性的关键功能。

NoteWizard follows a **local-first** data strategy, where all notes are stored locally by default.  
Backup and export features are essential for data safety and long-term accessibility.

---

## Supported Formats | 支持的格式

### Markdown (.md)

- 标准 Markdown 格式  
- 兼容主流编辑器与工具  
- 适合单篇笔记导入导出与跨工具使用  

Standard Markdown format:

- Compatible with most editors and tools  
- Ideal for single-note export or cross-tool migration

---

### NoteWizard Package (.nwp)

- NoteWizard 专有的数据包格式  
- 包含所有笔记内容、结构信息与元数据  
- 适合完整备份与设备间迁移  

The NoteWizard Package format:

- Proprietary `.nwp` format  
- Contains all notes, structure, and metadata  
- Recommended for full backup and device migration

---

## Import Notes | 导入笔记

### Import Markdown | 导入 Markdown

1. 选择 **文件 → 打开**（或 `Ctrl + O`）  
2. 选择 `.md` 文件  
3. 文件内容将加载到编辑器中  

1. Select **File → Open** (or `Ctrl + O`)  
2. Choose a `.md` file  
3. The content will be loaded into the editor

---

### Import NoteWizard Package | 导入 NoteWizard 数据包

- 通过文件菜单选择导入 `.nwp` 文件  
- 导入后将恢复完整的笔记结构与内容  

Importing a `.nwp` file restores the full dataset, including structure and metadata.

---

## Export Notes | 导出笔记

### Export Options | 导出选项

1. 选择 **文件 → 导出**（或 `Ctrl + E`）  
2. 选择导出格式  
3. 指定保存位置并完成导出  

1. Select **File → Export** (or `Ctrl + E`)  
2. Choose an export format  
3. Select a destination and complete the export

---

### Export Formats | 导出格式说明

- **Markdown (.md)**  
  标准 Markdown 格式，适合在其他编辑器中继续使用或进行版本控制。  

  Standard Markdown format for use in other editors or version control systems.

- **NoteWizard Package (.nwp)**  
  专有备份包格式，包含所有元数据和层级结构，适合完整备份与设备迁移。  

  Proprietary backup format containing full metadata and structure, ideal for migration.

---

## Restore Data | 数据恢复

- 从 `.nwp` 文件恢复可重建完整笔记体系  
- Markdown 文件可作为单篇或部分内容恢复  

Restoring from a `.nwp` file reconstructs the full note system.  
Markdown files are suitable for partial or selective restoration.

---

## Encryption Considerations | 加密注意事项

如果笔记启用了本地加密：

- 恢复或导入加密数据时需要正确的密码或恢复密钥  
- 未授权环境无法读取加密内容  

If local encryption is enabled:

- A valid password or recovery key is required to restore encrypted data  
- Encrypted content cannot be accessed without proper credentials

---

## Best Practices | 最佳实践

- 定期导出 `.nwp` 文件作为完整备份  
- 重要数据建议同时保留 Markdown 导出副本  
- 将备份存放在不同设备或离线介质中  

- Regularly export `.nwp` files for full backups  
- Keep Markdown exports for long-term readability  
- Store backups on separate devices or offline media

---

## Next | 下一步

- [Security | 安全](Security)  
- [User Guide | 用户指南](User-Guide)
