<template>
  <div class="space-page">
    <div class="page-head">
      <div><h2>网站空间</h2><p>管理静态网站文件、赠送域名和自定义域名</p></div>
      <div><el-button icon="el-icon-refresh" circle title="刷新" @click="load" /><el-button v-if="status.canCreateSpace" type="primary" icon="el-icon-plus" @click="showCreate">新建空间</el-button></div>
    </div>
    <div v-if="loading" class="state"><i class="el-icon-loading" /> 正在读取空间信息</div>
    <div v-else-if="loadError" class="state"><el-alert :title="loadError" type="error" :closable="false" show-icon /><el-button type="primary" plain @click="load">重新加载</el-button></div>
    <el-alert v-else-if="!status.featureEnabled" title="平台暂未开启空间功能" type="info" :closable="false" />
    <div v-else class="workspace">
      <aside class="space-list">
        <button v-for="item in spaces" :key="item.id" :class="['space-item', { active: item.id === selectedId }]" @click="selectSpace(item.id)">
          <strong>{{ item.name }}</strong><span>{{ item.categoryName }}</span><small>{{ size(item.usedBytes) }} / {{ size(item.quotaBytes) }}</small>
        </button>
        <div v-if="!spaces.length" class="no-space">尚未创建空间</div>
      </aside>
      <main v-if="current" class="space-main">
        <section class="summary">
          <div class="summary-title"><div><h3>{{ current.name }}</h3><a :href="current.url" target="_blank">{{ current.url }}</a></div><el-dropdown @command="spaceCommand"><el-button icon="el-icon-more" circle /><el-dropdown-menu slot="dropdown"><el-dropdown-item command="rename">修改名称</el-dropdown-item><el-dropdown-item command="prefix">修改赠送域名</el-dropdown-item><el-dropdown-item v-if="!current.isDefault" command="delete" divided>删除空间</el-dropdown-item></el-dropdown-menu></el-dropdown></div>
          <el-progress :percentage="percentage" :stroke-width="8" /><div class="usage">已用 {{ size(current.usedBytes) }}，共 {{ size(current.quotaBytes) }}</div>
        </section>
        <el-tabs v-model="tab" @tab-click="tabChanged">
          <el-tab-pane label="文件管理" name="files">
            <el-alert class="space-compliance" title="严禁存放违法违规内容，发现后将立即关闭空间。将文件拖到文件管理区域可实现快速上传。" type="warning" :closable="false" show-icon />
            <div class="file-toolbar">
              <el-breadcrumb separator-class="el-icon-arrow-right"><el-breadcrumb-item><button @click="goPath(-1)">根目录</button></el-breadcrumb-item><el-breadcrumb-item v-for="(part,index) in pathParts" :key="index"><button @click="goPath(index)">{{ part }}</button></el-breadcrumb-item></el-breadcrumb>
              <div class="file-actions"><el-button v-if="selectedFiles.length" icon="el-icon-download" :loading="downloading" @click="downloadSelected">打包下载（{{ selectedFiles.length }}）</el-button><el-button v-if="selectedFiles.length" type="danger" plain icon="el-icon-delete" @click="deleteSelected">删除选中（{{ selectedFiles.length }}）</el-button><el-button icon="el-icon-folder-add" @click="createFolder">新建文件夹</el-button><el-button icon="el-icon-folder-opened" :disabled="uploading" @click="$refs.folderInput.click()">上传文件夹</el-button><el-button type="primary" icon="el-icon-upload2" :loading="uploading" @click="$refs.fileInput.click()">上传文件</el-button><input ref="fileInput" class="hidden-input" type="file" multiple @change="uploadFiles"><input ref="folderInput" class="hidden-input" type="file" webkitdirectory directory multiple @change="uploadFiles"></div>
            </div>
            <div v-if="downloading" class="download-progress"><span>{{ downloadProgress === null ? '正在打包文件...' : '正在下载 ' + downloadProgress + '%' }}</span><el-progress :percentage="downloadProgress || 0" :show-text="false" /></div>
            <div class="file-browser" :class="{ 'is-dragging': isDragging }" @contextmenu.prevent="showBlankMenu" @dragenter.prevent.stop="dragEnter" @dragover.prevent.stop @dragleave.prevent.stop="dragLeave" @drop.prevent.stop="dropFiles">
              <div v-if="isDragging" class="drop-overlay"><i class="el-icon-upload2" /><strong>释放以上传文件或文件夹</strong></div>
              <el-table ref="fileTable" v-loading="filesLoading" :data="files" empty-text="此目录暂无文件" @selection-change="fileSelectionChanged" @row-dblclick="openItem" @row-contextmenu="showItemMenu">
                <el-table-column type="selection" width="44" />
                <el-table-column width="48"><template slot-scope="s"><i :class="s.row.isDirectory ? 'el-icon-folder' : 'el-icon-document'" /></template></el-table-column>
                <el-table-column prop="name" label="名称" min-width="260"><template slot-scope="s"><button class="file-name" @click="openItem(s.row)">{{ s.row.name }}</button></template></el-table-column>
                <el-table-column label="大小" width="120"><template slot-scope="s">{{ s.row.isDirectory ? '-' : size(s.row.size) }}</template></el-table-column>
                <el-table-column label="操作" width="240"><template slot-scope="s"><el-button v-if="!s.row.isDirectory" type="text" @click="downloadItem(s.row)">下载</el-button><el-button v-if="editable(s.row)" type="text" @click="editFile(s.row)">编辑</el-button><el-button type="text" @click="renameItem(s.row)">重命名</el-button><el-button type="text" class="danger" @click="deleteItem(s.row)">删除</el-button></template></el-table-column>
              </el-table>
            </div>
          </el-tab-pane>
          <el-tab-pane label="域名设置" name="domains">
            <section class="settings-band"><h3>赠送域名</h3><div class="domain-row"><a :href="current.url" target="_blank">{{ current.url }}</a><el-button type="text" @click="copy(current.url)">复制</el-button></div><p>域名前缀可在空间菜单中修改。</p></section>
            <section class="settings-band"><h3>绑定自定义域名</h3><p>请将自定义域名设置 {{ current.dnsRecordType || 'CNAME' }} 记录到 <strong>{{ current.dnsTarget || current.cnameTarget }}</strong></p><div class="domain-add"><el-input v-model.trim="domainInput" placeholder="例如 www.example.com" /><el-button @click="copy(current.dnsTarget || current.cnameTarget)">复制 {{ current.dnsRecordType || 'CNAME' }} 目标</el-button><el-button type="primary" @click="addDomain">添加</el-button></div>
              <el-table :data="current.domains || []"><el-table-column prop="domain" label="域名" /><el-table-column label="状态" width="110"><template slot-scope="s"><el-tag :type="s.row.isVerified ? 'success' : 'warning'">{{ s.row.isVerified ? '已验证' : '待验证' }}</el-tag></template></el-table-column><el-table-column label="操作" width="150"><template slot-scope="s"><el-button v-if="!s.row.isVerified" type="text" @click="verifyDomain(s.row)">验证</el-button><el-button type="text" class="danger" @click="removeDomain(s.row)">删除</el-button></template></el-table-column></el-table>
            </section>
          </el-tab-pane>
          <el-tab-pane label="整站发布" name="deploy">
            <section class="settings-band"><h3>ZIP 整站发布</h3><p>上传后会整体替换当前网站文件。单个文件请使用文件管理中的上传。</p><el-upload drag action="" accept=".zip" :auto-upload="false" :limit="1" :file-list="zipList" :on-change="selectZip" :on-remove="removeZip"><i class="el-icon-upload" /><div class="el-upload__text">拖入 ZIP 文件，或<em>点击选择</em></div></el-upload><el-progress v-if="deploying" :percentage="deployProgress" :status="deployProgress === 100 ? 'success' : undefined" /><el-button type="primary" icon="el-icon-upload2" :loading="deploying" :disabled="!zipFile" @click="deployZip">{{ deploying ? '上传中 ' + deployProgress + '%' : '上传并发布' }}</el-button></section>
          </el-tab-pane>
          <!-- 暂时隐藏独立空间卡页签，后续需要恢复时移除 v-if 即可。 -->
          <el-tab-pane v-if="false" label="空间卡" name="card">
            <section class="settings-band"><h3>兑换空间卡</h3><p>空间卡可以延长当前空间有效期或提升配额，也可以创建新空间。</p><div class="card-redeem"><el-input v-model.trim="cardCode" placeholder="输入空间卡卡号" /><el-button type="primary" @click="redeemCard">兑换到当前空间</el-button></div></section>
          </el-tab-pane>
        </el-tabs>
      </main>
      <main v-else class="empty"><i class="el-icon-folder-opened" /><p>暂无可用的网站空间</p><el-button v-if="status.canCreateSpace" type="primary" @click="showCreate">新建空间</el-button></main>
    </div>
    <el-dialog title="新建网站空间" :visible.sync="createVisible" width="520px"><el-form :model="createForm" label-width="110px"><el-form-item label="空间卡号" required><el-input v-model.trim="createForm.cardCode" maxlength="64" placeholder="请输入未使用的空间卡号" /></el-form-item><el-form-item label="空间名称"><el-input v-model.trim="createForm.name" maxlength="100" /></el-form-item><el-form-item label="赠送域名"><el-input v-model.trim="createForm.hostPrefix" placeholder="自定义域名前缀" /><div class="form-help">3-63 位小写字母、数字或连字符，不能使用 www；留空时自动生成</div></el-form-item><el-alert title="系统会按空间卡自动匹配分类，并分配当前负载最低的在线服务器。" type="info" :closable="false" show-icon /></el-form><span slot="footer"><el-button @click="createVisible=false">取消</el-button><el-button type="primary" :loading="creating" @click="createSpace">使用空间卡创建</el-button></span></el-dialog>
    <el-dialog :title="editorPath" :visible.sync="editorVisible" width="760px"><el-input v-model="editorContent" type="textarea" :rows="20" resize="vertical" /><span slot="footer"><el-button @click="editorVisible=false">取消</el-button><el-button type="primary" :loading="saving" @click="saveFile">保存</el-button></span></el-dialog>
    <div v-if="contextMenu.visible" class="file-context-menu" :style="{ left: contextMenu.x + 'px', top: contextMenu.y + 'px' }" @click.stop @contextmenu.prevent>
      <template v-if="contextMenu.item">
        <button v-if="contextMenu.item.isDirectory || editable(contextMenu.item)" @click="contextAction('open')"><i :class="contextMenu.item.isDirectory ? 'el-icon-folder-opened' : 'el-icon-edit'" />{{ contextMenu.item.isDirectory ? '打开' : '编辑' }}</button>
        <button v-if="!contextMenu.item.isDirectory" @click="contextAction('download')"><i class="el-icon-download" />下载</button>
        <button @click="contextAction('copy')"><i class="el-icon-document-copy" />复制</button>
        <button @click="contextAction('rename')"><i class="el-icon-edit-outline" />重命名</button>
        <button class="danger" @click="contextAction('delete')"><i class="el-icon-delete" />删除</button>
      </template>
      <template v-else>
        <button @click="contextAction('new-file')"><i class="el-icon-document-add" />新建文件</button>
        <button @click="contextAction('new-folder')"><i class="el-icon-folder-add" />新建文件夹</button>
        <button @click="contextAction('upload')"><i class="el-icon-upload2" />上传文件</button>
        <button :disabled="!fileClipboard" @click="contextAction('paste')"><i class="el-icon-document-copy" />粘贴</button>
      </template>
    </div>
  </div>
</template>
<script>
export default {
  data() { return { status: { categories: [], spaces: [] }, selectedId: null, tab: 'files', loading: false, loadError: '', filesLoading: false, files: [], selectedFiles: [], currentPath: '', createVisible: false, creating: false, createForm: { cardCode: '', name: '', hostPrefix: '' }, domainInput: '', zipFile: null, zipList: [], deploying: false, deployProgress: 0, uploading: false, downloading: false, downloadProgress: null, dragDepth: 0, isDragging: false, editorVisible: false, editorPath: '', editorContent: '', saving: false, cardCode: '', contextMenu: { visible: false, x: 0, y: 0, item: null }, fileClipboard: null }; },
  computed: {
    spaces() { return this.status.spaces || []; },
    current() { return this.spaces.find(x => x.id === this.selectedId) || null; },
    percentage() { return this.current ? Math.min(100, Math.round(Number(this.current.usedBytes || 0) * 100 / Number(this.current.quotaBytes || 1))) : 0; },
    pathParts() { return this.currentPath ? this.currentPath.split('/') : []; }
  },
  created() { this.load(); },
  mounted() { document.addEventListener('click', this.closeContextMenu); window.addEventListener('resize', this.closeContextMenu); window.addEventListener('scroll', this.closeContextMenu, true); },
  beforeDestroy() { document.removeEventListener('click', this.closeContextMenu); window.removeEventListener('resize', this.closeContextMenu); window.removeEventListener('scroll', this.closeContextMenu, true); },
  methods: {
    size(v) { const n = Number(v || 0); if (n < 1024) return n + ' B'; if (n < 1048576) return (n / 1024).toFixed(1) + ' KB'; if (n < 1073741824) return (n / 1048576).toFixed(1) + ' MB'; return (n / 1073741824).toFixed(2) + ' GB'; },
    errorText(error, fallback) { const value = error && error.response ? error.response.data : error; return (value && (value.error || value.message || value.Message)) || (typeof value === 'string' ? value : '') || fallback; },
    async load() { this.loading = true; this.loadError = ''; try { const r = await this.$api.space.status(); this.status = r.data || { categories: [], spaces: [] }; if (!this.spaces.some(x => x.id === this.selectedId)) this.selectedId = this.spaces.length ? this.spaces[0].id : null; if (this.current && this.tab === 'files') await this.listFiles(); } catch (e) { this.loadError = this.errorText(e, '空间信息加载失败，请稍后重试'); } finally { this.loading = false; } },
    showCreate() { this.createForm = { cardCode: '', name: '我的网站', hostPrefix: '' }; this.createVisible = true; },
    async createSpace() { if (!this.createForm.cardCode) return this.$message.warning('请输入空间卡号'); if (!this.createForm.name) return this.$message.warning('请输入空间名称'); if ((this.createForm.hostPrefix || '').trim().toLowerCase() === 'www') return this.$message.warning('赠送域名前缀不能使用 www'); this.creating = true; try { const r = await this.$api.space.open(this.createForm); this.createVisible = false; await this.load(); this.selectedId = r.data.id; await this.listFiles(); this.$message.success('空间创建成功'); } catch (e) { this.$message.error(this.errorText(e, '空间创建失败')); } finally { this.creating = false; } },
    async selectSpace(id) { this.closeContextMenu(); this.selectedId = id; this.currentPath = ''; if (this.tab === 'files') await this.listFiles(); },
    async gatewayRequest(config) { return this.$api.space.gateway(this.selectedId, config); },
    async listFiles() { if (!this.current) return; this.filesLoading = true; this.selectedFiles = []; try { const r = await this.gatewayRequest({ method: 'get', url: '/api/files', params: { path: this.currentPath } }); this.files = r.data.items || []; this.current.usedBytes = r.data.usedBytes; } catch (e) { this.$message.error(this.errorText(e, '文件列表读取失败')); } finally { this.filesLoading = false; } },
    join(name) { return [this.currentPath, name].filter(Boolean).join('/'); }, openItem(item) { if (item.isDirectory) { this.currentPath = this.join(item.name); this.listFiles(); } else if (this.editable(item)) this.editFile(item); },
    goPath(index) { this.currentPath = index < 0 ? '' : this.pathParts.slice(0, index + 1).join('/'); this.listFiles(); }, editable(item) { return !item.isDirectory && /\.(html?|css|js|json|txt|xml|md|csv|svg)$/i.test(item.name); },
    fileNameOptions(inputValue) { return { inputValue, inputPattern: /^[^\\/:*?"<>|.][^\\/:*?"<>|]*$/, inputErrorMessage: '名称不正确' }; },
    async createFile() { const r = await this.$prompt('请输入文件名称', '新建文件', this.fileNameOptions('index.html')); await this.gatewayRequest({ method: 'post', url: '/api/files/content', data: { path: this.join(r.value), content: '' } }); await this.listFiles(); },
    async createFolder() { const r = await this.$prompt('请输入文件夹名称', '新建文件夹', { inputPattern: /^[^\\/:*?"<>|.][^\\/:*?"<>|]*$/, inputErrorMessage: '文件夹名称不正确' }); await this.gatewayRequest({ method: 'post', url: '/api/files/directory', data: { path: this.join(r.value) } }); await this.listFiles(); },
    async uploadFiles(event) { const selected = Array.from(event.target.files || []).map(file => ({ file, relativePath: file.webkitRelativePath || file.name })); event.target.value = ''; await this.uploadSelection(selected, []); },
    async uploadSelection(selected, emptyDirectories) { if ((!selected.length && !emptyDirectories.length) || this.uploading) return; this.uploading = true; try { for (const relativePath of emptyDirectories.sort((a, b) => a.split('/').length - b.split('/').length)) { try { await this.gatewayRequest({ method: 'post', url: '/api/files/directory', data: { path: this.join(relativePath) } }); } catch (e) { if (!/already exists/i.test(this.errorText(e, ''))) throw e; } } if (selected.length) { const form = new FormData(); selected.forEach(item => form.append('files', item.file, item.relativePath.replace(/^\/+/, '').replace(/\\/g, '/'))); await this.gatewayRequest({ method: 'post', url: '/api/files/upload', params: { path: this.currentPath }, data: form }); } this.$message.success('上传完成'); await this.listFiles(); } catch (e) { this.$message.error(this.errorText(e, '文件上传失败')); } finally { this.uploading = false; } },
    dragEnter() { this.dragDepth += 1; this.isDragging = true; },
    dragLeave() { this.dragDepth = Math.max(0, this.dragDepth - 1); if (!this.dragDepth) this.isDragging = false; },
    async dropFiles(event) { this.dragDepth = 0; this.isDragging = false; if (this.uploading) return; const items = Array.from(event.dataTransfer.items || []); const entries = items.map(item => item.webkitGetAsEntry && item.webkitGetAsEntry()).filter(Boolean); if (!entries.length) return this.uploadSelection(Array.from(event.dataTransfer.files || []).map(file => ({ file, relativePath: file.name })), []); try { const selected = []; const emptyDirectories = []; for (const entry of entries) await this.walkEntry(entry, '', selected, emptyDirectories); await this.uploadSelection(selected, emptyDirectories); } catch (e) { this.$message.error(this.errorText(e, '无法读取拖入的文件夹')); } },
    entryFile(entry) { return new Promise((resolve, reject) => entry.file(resolve, reject)); },
    readDirectory(entry) { return new Promise((resolve, reject) => { const reader = entry.createReader(); const all = []; const read = () => reader.readEntries(batch => { if (!batch.length) return resolve(all); all.push(...batch); read(); }, reject); read(); }); },
    async walkEntry(entry, parent, selected, emptyDirectories) { const relativePath = [parent, entry.name].filter(Boolean).join('/'); if (entry.isFile) { selected.push({ file: await this.entryFile(entry), relativePath }); return; } if (!entry.isDirectory) return; const children = await this.readDirectory(entry); if (!children.length) { emptyDirectories.push(relativePath); return; } for (const child of children) await this.walkEntry(child, relativePath, selected, emptyDirectories); },
    async editFile(item) { this.editorPath = this.join(item.name); try { const r = await this.gatewayRequest({ method: 'get', url: '/api/files/content', params: { path: this.editorPath } }); this.editorContent = r.data.content || ''; this.editorVisible = true; } catch (e) { this.$message.error(this.errorText(e, '文件读取失败')); } },
    async saveFile() { this.saving = true; try { await this.gatewayRequest({ method: 'post', url: '/api/files/content', data: { path: this.editorPath, content: this.editorContent } }); this.editorVisible = false; this.$message.success('文件已保存'); await this.listFiles(); } finally { this.saving = false; } },
    async renameItem(item) { const r = await this.$prompt('请输入新名称', '重命名', { inputValue: item.name }); await this.gatewayRequest({ method: 'post', url: '/api/files/move', data: { source: this.join(item.name), target: this.join(r.value) } }); await this.listFiles(); },
    async deleteItem(item) { await this.$confirm('确定删除“' + item.name + '”吗？文件夹中的内容也会被删除。', '删除确认', { type: 'warning' }); await this.gatewayRequest({ method: 'post', url: '/api/files/delete', data: { path: this.join(item.name) } }); await this.listFiles(); },
    fileSelectionChanged(rows) { this.selectedFiles = rows || []; },
    async deleteSelected() { if (!this.selectedFiles.length) return; const count = this.selectedFiles.length; await this.$confirm('确定删除选中的 ' + count + ' 项吗？文件夹中的内容也会被删除。', '批量删除确认', { type: 'warning' }); try { const r = await this.gatewayRequest({ method: 'post', url: '/api/files/delete-batch', data: { paths: this.selectedFiles.map(item => this.join(item.name)) } }); if (this.current && r.data) this.current.usedBytes = r.data.usedBytes; this.$message.success('已删除 ' + count + ' 项'); await this.listFiles(); } catch (e) { this.$message.error(this.errorText(e, '批量删除失败')); } },
    async downloadItem(item) { if (!item || item.isDirectory) return; await this.download({ method: 'get', url: '/api/files/download', params: { path: this.join(item.name) } }, item.name, false); },
    async downloadSelected() { if (!this.selectedFiles.length) return; await this.download({ method: 'post', url: '/api/files/download-batch', data: { paths: this.selectedFiles.map(item => this.join(item.name)) } }, 'website-files.zip', true); },
    async download(config, fallbackName, packing) { if (this.downloading) return; this.downloading = true; this.downloadProgress = packing ? null : 0; try { const response = await this.gatewayRequest({ ...config, responseType: 'blob', onDownloadProgress: event => { if (event.total) this.downloadProgress = Math.min(100, Math.round(event.loaded * 100 / event.total)); } }); const disposition = response.headers && response.headers['content-disposition']; const match = disposition && disposition.match(/filename\*=UTF-8''([^;]+)/i); const name = match ? decodeURIComponent(match[1]) : fallbackName; const blobUrl = URL.createObjectURL(response.data); const link = document.createElement('a'); link.href = blobUrl; link.download = name; document.body.appendChild(link); link.click(); document.body.removeChild(link); URL.revokeObjectURL(blobUrl); this.downloadProgress = 100; } catch (e) { this.$message.error(this.errorText(e, '文件下载失败')); } finally { this.downloading = false; this.downloadProgress = null; } },
    showContextMenu(event, item) { event.preventDefault(); event.stopPropagation(); const width = 168; const height = item ? (item.isDirectory ? 168 : 206) : 168; this.contextMenu = { visible: true, x: Math.max(8, Math.min(event.clientX, window.innerWidth - width - 8)), y: Math.max(8, Math.min(event.clientY, window.innerHeight - height - 8)), item: item || null }; },
    showItemMenu(row, column, event) { this.showContextMenu(event, row); },
    showBlankMenu(event) { this.showContextMenu(event, null); },
    closeContextMenu() { this.contextMenu.visible = false; },
    async contextAction(action) { const item = this.contextMenu.item; this.closeContextMenu(); try { if (action === 'open') return this.openItem(item); if (action === 'download') return await this.downloadItem(item); if (action === 'copy') return this.copyItem(item); if (action === 'rename') return await this.renameItem(item); if (action === 'delete') return await this.deleteItem(item); if (action === 'new-file') return await this.createFile(); if (action === 'new-folder') return await this.createFolder(); if (action === 'upload') return this.$refs.fileInput.click(); if (action === 'paste') return await this.pasteItem(); } catch (e) { if (e !== 'cancel' && e !== 'close' && e !== 'abort') this.$message.error(this.errorText(e, '文件操作失败')); } },
    copyItem(item) { this.fileClipboard = { spaceId: this.selectedId, path: this.join(item.name), parentPath: this.currentPath, name: item.name, isDirectory: item.isDirectory }; this.$message.success('已复制，可在目标目录右键粘贴'); },
    copyName(name) { const dot = name.lastIndexOf('.'); return dot > 0 ? name.slice(0, dot) + '-副本' + name.slice(dot) : name + '-副本'; },
    async pasteItem() { if (!this.fileClipboard) return; if (this.fileClipboard.spaceId !== this.selectedId) return this.$message.warning('暂不支持跨空间复制'); const defaultName = this.fileClipboard.parentPath === this.currentPath ? this.copyName(this.fileClipboard.name) : this.fileClipboard.name; const r = await this.$prompt('请输入复制后的名称', '粘贴', this.fileNameOptions(defaultName)); const response = await this.gatewayRequest({ method: 'post', url: '/api/files/copy', data: { source: this.fileClipboard.path, target: this.join(r.value) } }); if (this.current && response.data) this.current.usedBytes = response.data.usedBytes; await this.listFiles(); this.$message.success('复制成功'); },
    async spaceCommand(command) { try { if (command === 'rename') { const r = await this.$prompt('请输入空间名称', '修改名称', { inputValue: this.current.name }); await this.$api.space.rename(this.current.id, r.value); await this.load(); } else if (command === 'prefix') { const r = await this.$prompt('请输入赠送域名前缀', '修改赠送域名', { inputValue: this.current.hostPrefix, inputPattern: /^(?!www$)[a-z0-9](?:[a-z0-9-]{1,61}[a-z0-9])$/, inputErrorMessage: '请输入 3-63 位小写字母、数字或连字符，且不能使用 www' }); await this.$api.space.changeHostPrefix(this.current.id, r.value); await this.load(); } else { await this.$confirm('删除空间会永久删除其中的全部文件，确定继续吗？', '删除空间', { type: 'warning' }); await this.$api.space.remove(this.current.id); this.selectedId = null; await this.load(); } } catch (e) { if (e !== 'cancel' && e !== 'close' && e !== 'abort') this.$message.error(this.errorText(e, '空间操作失败')); } },
    tabChanged() { if (this.tab === 'files') this.listFiles(); }, async addDomain() { if (!this.domainInput) return; const value = this.domainInput.trim().replace(/\.$/, '').toLowerCase(); if ((this.current.domains || []).some(item => item.domain.toLowerCase() === value)) return this.$message.warning('该域名已存在，请勿重复绑定'); try { await this.$api.space.addDomain(this.current.id, value); this.domainInput = ''; this.$message.success('域名已添加'); await this.load(); } catch (e) { this.$message.error(this.errorText(e, '域名添加失败')); } },
    async verifyDomain(row) { try { await this.$api.space.verifyDomain(row.id); this.$message.success('域名验证成功'); } finally { await this.load(); } }, async removeDomain(row) { await this.$confirm('确定解除该域名绑定吗？', '解除绑定'); await this.$api.space.removeDomain(row.id); await this.load(); },
    selectZip(file) { this.zipFile = file.raw; this.zipList = [file]; }, removeZip() { this.zipFile = null; this.zipList = []; },
    async deployZip() {
      if (!this.zipFile || this.deploying) return;
      this.deploying = true; this.deployProgress = 0;
      const random = new Uint32Array(4); window.crypto.getRandomValues(random);
      const uploadId = Array.from(random).map(value => value.toString(16).padStart(8, '0')).join('');
      const chunkSize = 2 * 1024 * 1024;
      const total = Math.ceil(this.zipFile.size / chunkSize);
      try {
        for (let index = 0; index < total; index += 1) {
          const chunk = this.zipFile.slice(index * chunkSize, Math.min(this.zipFile.size, (index + 1) * chunkSize));
          await this.gatewayRequest({ method: 'post', url: '/api/upload/chunk', params: { uploadId, index, total, size: this.zipFile.size }, data: chunk, headers: { 'Content-Type': 'application/octet-stream' } });
          this.deployProgress = Math.min(99, Math.round((index + 1) * 100 / total));
        }
        await this.gatewayRequest({ method: 'post', url: '/api/upload/complete', params: { uploadId } });
        this.deployProgress = 100; this.$message.success('网站发布成功'); this.removeZip(); await this.load();
      } catch (e) {
        try { await this.gatewayRequest({ method: 'post', url: '/api/upload/abort', params: { uploadId } }); } catch (_) {}
        this.$message.error(this.errorText(e, '网站发布失败'));
      } finally { this.deploying = false; }
    },
    async redeemCard() { if (!this.cardCode) return; await this.$api.space.redeem({ code: this.cardCode, spaceId: this.current.id }); this.cardCode = ''; this.$message.success('空间卡兑换成功'); await this.load(); },
    async copy(value) {
      if (!value) return;
      try {
        if (navigator.clipboard && window.isSecureContext) {
          await navigator.clipboard.writeText(value);
        } else {
          const input = document.createElement('textarea');
          input.value = value;
          input.style.position = 'fixed';
          input.style.opacity = '0';
          document.body.appendChild(input);
          input.select();
          const copied = document.execCommand('copy');
          document.body.removeChild(input);
          if (!copied) throw new Error('Copy command failed');
        }
        this.$message.success('已复制');
      } catch (_) {
        this.$message.error('复制失败，请手动复制');
      }
    }
  }
};
</script>
<style scoped>
.space-page{padding:24px;min-height:calc(100vh - 90px);background:#f5f7fa;color:#263445}.page-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}.page-head h2{margin:0 0 5px;font-size:22px}.page-head p,.settings-band p,.form-help{margin:0;color:#778899;font-size:13px}.state{padding:70px 20px;text-align:center}.state .el-button{margin-top:16px}.workspace{display:grid;grid-template-columns:220px minmax(0,1fr);gap:16px;min-height:620px}.space-list{background:#fff;border:1px solid #dfe5ec;padding:8px}.space-item{display:block;width:100%;padding:13px 12px;border:0;border-left:3px solid transparent;background:transparent;text-align:left;cursor:pointer}.space-item:hover{background:#f5f7fa}.space-item.active{border-left-color:#1686d9;background:#edf6fd}.space-item strong,.space-item span,.space-item small{display:block}.space-item span,.space-item small{margin-top:5px;color:#778899}.no-space{padding:38px 8px;text-align:center;color:#909399}.space-main,.empty{min-width:0;background:#fff;border:1px solid #dfe5ec;padding:20px}.summary{padding-bottom:16px;border-bottom:1px solid #ebeef5}.summary-title{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:16px}.summary h3{margin:0 0 6px;font-size:18px}.summary a,.domain-row a{color:#1976bd}.usage{margin-top:8px;color:#778899;font-size:12px}.space-compliance{margin-top:8px}.file-toolbar{display:flex;align-items:flex-start;flex-direction:column;gap:12px;padding:12px 0 16px}.file-actions{display:flex;align-items:center;flex-wrap:wrap;gap:10px}.file-actions .el-button+.el-button{margin-left:0}.download-progress{display:grid;grid-template-columns:120px minmax(0,1fr);align-items:center;gap:12px;margin:-4px 0 14px;color:#606266;font-size:13px}.el-breadcrumb button,.file-name{padding:0;border:0;background:transparent;color:inherit;cursor:pointer}.el-breadcrumb button:hover,.file-name:hover{color:#1686d9}.file-browser{position:relative;min-height:360px}.file-browser.is-dragging{outline:2px dashed #1686d9;outline-offset:-2px}.drop-overlay{position:absolute;inset:0;z-index:20;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;background:rgba(237,246,253,.94);color:#1686d9;pointer-events:none}.drop-overlay i{font-size:42px}.drop-overlay strong{font-size:16px}.hidden-input{display:none}.danger{color:#f56c6c!important}.file-context-menu{position:fixed;z-index:4000;width:160px;padding:5px 0;border:1px solid #dcdfe6;background:#fff;box-shadow:0 6px 18px rgba(0,0,0,.16)}.file-context-menu button{display:flex;align-items:center;gap:9px;width:100%;height:38px;padding:0 16px;border:0;background:#fff;color:#303133;text-align:left;cursor:pointer}.file-context-menu button:hover{background:#f2f6fc;color:#1686d9}.file-context-menu button:disabled{color:#c0c4cc;background:#fff;cursor:not-allowed}.file-context-menu button i{width:16px;text-align:center}.settings-band{padding:8px 0 24px}.settings-band+.settings-band{border-top:1px solid #ebeef5;padding-top:24px}.settings-band h3{margin:0 0 10px;font-size:16px}.domain-row,.domain-add,.card-redeem{display:flex;align-items:center;gap:10px}.domain-add,.card-redeem{max-width:760px;margin:16px 0}.settings-band .el-upload{margin:18px 0}.empty{display:flex;flex-direction:column;align-items:center;justify-content:center;color:#778899}.empty i{font-size:52px}.empty .el-button{margin-top:10px}@media(max-width:900px){.workspace{grid-template-columns:1fr}.space-list{display:flex;overflow-x:auto}.space-item{min-width:180px}.domain-add,.card-redeem{align-items:stretch;flex-direction:column}}
</style>
