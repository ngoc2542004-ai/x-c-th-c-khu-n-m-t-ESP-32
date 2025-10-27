<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quản Lý Khuôn Mặt ESP32-CAM</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        :root {
            --primary: #5E5DF0;
            --success: #10b981;
            --danger: #ef4444;
            --warning: #f59e0b;
            --dark-bg: #121829;
            --card-bg: rgba(255, 255, 255, 0.05);
            --card-border: rgba(255, 255, 255, 0.1);
            --text-light: #F9FAFB;
            --text-muted: #9CA3AF;
        }
        body {
            font-family: 'Inter', sans-serif;
            background: var(--dark-bg);
            min-height: 100vh;
            padding: 20px;
            color: var(--text-light);
            background-image: radial-gradient(circle at 1px 1px, rgba(255,255,255,0.03) 1px, transparent 0);
            background-size: 20px 20px;
        }
        .container { 
            max-width: 1200px; 
            margin: 0 auto; 
        }
        .header { 
            text-align: center; 
            margin-bottom: 40px; 
            animation: fadeIn 0.8s ease-out; 
        }
        .header h1 { 
            font-size: 2.75rem; 
            font-weight: 700;
            margin-bottom: 10px; 
            background: linear-gradient(90deg, #5E5DF0, #AE50D4);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .header p {
            font-size: 1.1rem;
            color: var(--text-muted);
        }

        .main-layout {
            display: grid;
            grid-template-columns: 1fr;
            gap: 24px;
        }

        @media (min-width: 992px) {
            .main-layout {
                grid-template-columns: 350px 1fr;
            }
        }

        .card {
            background: var(--card-bg);
            backdrop-filter: blur(20px);
            border-radius: 16px;
            padding: 24px;
            border: 1px solid var(--card-border);
            box-shadow: 0 8px 32px rgba(0,0,0,0.1);
            animation: slideUp 0.6s ease-out forwards;
            opacity: 0;
        }
        
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .card h2 { 
            color: var(--text-light); 
            margin-bottom: 20px; 
            font-size: 1.25rem;
            font-weight: 600;
            border-bottom: 1px solid var(--card-border);
            padding-bottom: 10px;
        }
        
        .input-group { margin-bottom: 16px; }
        .input-group label { 
            margin-bottom: 8px; 
            font-weight: 500; 
            display: block; 
            color: var(--text-muted);
            font-size: 0.875rem;
        }
        .input-group input {
            width: 100%;
            padding: 12px;
            border: 1px solid var(--card-border);
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.05);
            color: var(--text-light);
            font-size: 1rem;
            transition: all 0.3s ease;
        }
        .input-group input:focus {
            background: rgba(255, 255, 255, 0.1);
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 3px rgba(94, 93, 240, 0.3);
        }
        
        .btn {
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            font-size: 0.95rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 5px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            text-decoration: none;
        }
        .btn:hover { 
            transform: translateY(-2px); 
            box-shadow: 0 4px 12px rgba(0,0,0,0.2); 
        }
        .btn-primary { background: var(--primary); color: white; }
        .btn-success { background: var(--success); color: white; }
        .btn-danger { background: var(--danger); color: white; }
        .btn-warning { background: var(--warning); color: white; }
        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: var(--text-light);
            border: 1px solid var(--card-border);
        }
        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.15);
        }

        .button-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 10px;
        }
        @media (min-width: 480px) {
            .button-grid {
                grid-template-columns: 1fr 1fr;
            }
        }
        @media (min-width: 992px) {
            .button-grid {
                grid-template-columns: 1fr;
            }
        }
         @media (min-width: 1100px) {
            .button-grid {
                grid-template-columns: 1fr 1fr;
            }
        }


        .face-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 16px;
        }
        .face-item {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 12px;
            padding: 16px;
            color: var(--text-light);
            transition: all 0.3s ease;
        }
        .face-item:hover { 
            transform: translateY(-4px); 
            background: rgba(255, 255, 255, 0.08);
            border-color: var(--primary);
        }
        .face-item-header {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 10px;
        }
        .face-item-header .icon {
            flex-shrink: 0;
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .face-item-header .name {
            font-size: 1.1rem;
            font-weight: 600;
            word-break: break-all;
        }
        .face-item p { 
            font-size: 0.875rem; 
            color: var(--text-muted); 
            margin-bottom: 15px; 
            padding-left: 46px; /* Align with name */
        }
        .face-actions { 
            display: flex; 
            gap: 8px; 
            padding-left: 46px; /* Align with name */
        }
        .face-actions .btn-danger { 
            flex: 1;
            padding: 8px; 
            font-size: 0.875rem; 
        }
        
        .status {
            padding: 12px;
            border-radius: 8px;
            margin-top: 15px;
            text-align: center;
            font-weight: 500;
            font-size: 0.9rem;
        }
        .status.success { background: rgba(16, 185, 129, 0.1); border: 1px solid var(--success); color: var(--success); }
        .status.error { background: rgba(239, 68, 68, 0.1); border: 1px solid var(--danger); color: var(--danger); }
        .status.info { background: rgba(94, 93, 240, 0.1); border: 1px solid var(--primary); color: var(--primary); }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Thêm style cho footer */
        .footer-card {
            grid-column: 1 / -1; /* Kéo dài toàn bộ cột */
        }
        .footer-card h2 {
            color: var(--warning);
            border-bottom-color: rgba(245, 158, 11, 0.3);
        }
        .footer-card p {
            font-size: 0.95rem;
            line-height: 1.6;
            color: var(--text-muted);
        }
        .footer-card code {
            background: rgba(0,0,0,0.3);
            color: var(--text-light);
            padding: 2px 6px;
            border-radius: 4px;
            font-family: monospace;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Quản Lý Nhận Diện</h1>
            <p>Hệ thống quản lý và đăng ký khuôn mặt cho ESP32-CAM</p>
        </div>

        <div class="main-layout">
            <!-- Cột bên trái: Cài đặt & Thêm mới -->
            <aside class="left-panel">
                <div class="card" style="animation-delay: 0.1s;">
                    <h2>⚙️ Cấu hình ESP32-CAM</h2>
                    <div class="input-group">
                        <label for="esp32ip">Địa chỉ IP ESP32:</label>
                        <input type="text" id="esp32ip" placeholder="192.168.1.100">
                    </div>
                    <div class="input-group">
                        <label for="esp32port">Port:</label>
                        <input type="text" id="esp32port" placeholder="80">
                    </div>
                    <button class="btn btn-primary" onclick="saveAndTestConnection()" style="width: 100%;">
                        <!-- SVG Icon: Plug -->
                        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22v-5"></path><path d="M9 8V2"></path><path d="M15 8V2"></path><path d="M18 8h-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4H3v8h18V8Z"></path><path d="M3 17h18"></path></svg>
                        Lưu & Kiểm tra
                    </button>
                </div>

                <div class="card" style="margin-top: 24px; animation-delay: 0.2s;">
                    <h2>📸 Thêm Khuôn Mặt Mới</h2>
                    <div class="input-group">
                        <label for="newUserName">Tên người dùng:</label>
                        <input type="text" id="newUserName" placeholder="Nhập tên...">
                    </div>
                    <div class="button-grid">
                        <button class="btn btn-success" onclick="enrollFace()">
                            <!-- SVG Icon: User Plus -->
                            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><line x1="19" x2="19" y1="8" y2="14"></line><line x1="22" x2="16" y1="11" y2="11"></line></svg>
                            Thêm Khuôn Mặt
                        </button>
                        <button class="btn btn-secondary" onclick="refreshFaceList()">
                            <!-- SVG Icon: Refresh -->
                            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"></path><path d="M21 3v5h-5"></path><path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16"></path><path d="M3 21v-5h5"></path></svg>
                            Làm mới
                        </button>
                    </div>
                    <div id="enrollStatus"></div>
                </div>
            </aside>

            <!-- Cột bên phải: Danh sách -->
            <main class="right-panel">
                <div class="card" style="animation-delay: 0.3s;">
                    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
                        <h2 style="margin: 0; border: none; padding: 0;">👥 Danh Sách Khuôn Mặt</h2>
                        <div>
                            <button class="btn btn-warning" onclick="goToUnlockPage()" title="Mở trang nhận diện">
                                <!-- SVG Icon: Unlock -->
                                <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect><path d="M7 11V7a5 5 0 0 1 9.9-1"></path></svg>
                                Nhận diện
                            </button>
                            <button class="btn btn-danger" onclick="deleteAllFaces()" title="Xóa tất cả">
                                <!-- SVG Icon: Trash -->
                                <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"></path><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"></path><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"></path></svg>
                                Xóa tất cả
                            </button>
                        </div>
                    </div>
                    
                    <div class="face-list" id="faceList">
                        <p style="color: var(--text-muted); text-align: center; grid-column: 1 / -1;">Nhấn "Làm mới" để tải...</p>
                    </div>
                </div>
            </main>

            <!-- Ghi chú quan trọng về GitHub -->
            <footer class="card footer-card" style="animation-delay: 0.4s;">
                <h2>⚠️ Ghi Chú Quan Trọng (GitHub)</h2>
                <p>
                    Trang web này giao tiếp với ESP32-CAM qua địa chỉ IP (ví dụ: <code>http://192.168.1.100</code>).
                    <br><br>
                    Do chính sách bảo mật "Mixed Content" của trình duyệt, bạn <strong>KHÔNG THỂ</strong> chạy trang web này từ một tên miền <code>https://</code> (như <strong>GitHub Pages</strong>) để gọi đến một địa chỉ <code>http://</code> (là ESP32).
                    <br><br>
                    <strong>Cách sử dụng đúng:</strong> Hãy tải file <code>index.html</code> và <code>unlock.html</code> về máy tính của bạn và <strong>mở file <code>index.html</code> trực tiếp bằng cách double-click</strong>. Trang web sẽ chạy qua giao thức <code>file:///</code> và có thể kết nối với ESP32 (với điều kiện code ESP32 đã có CORS header).
                </p>
                <a href="https://github.com" target="_blank" class="btn btn-secondary" style="margin-top: 20px;">
                    <!-- SVG Icon: GitHub -->
                    <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.91 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"></path></svg>
                    GitHub
                </a>
            </footer>
        </div>
    </div>

    <script>
        function getESP32URL() {
            const ip = document.getElementById('esp32ip').value.trim();
            const port = document.getElementById('esp32port').value.trim();
            if (!ip || !port) {
                showStatus('enrollStatus', '⚠️ Vui lòng nhập IP và Port!', 'error');
                return null;
            }
            return `http://${ip}:${port}`;
        }

        function showStatus(elementId, message, type) {
            const element = document.getElementById(elementId);
            if (element) {
                element.innerHTML = `<div class="status ${type}">${message}</div>`;
                setTimeout(() => {
                    if (element.innerHTML.includes(message)) {
                        element.innerHTML = '';
                    }
                }, 5000);
            }
        }

        async function saveAndTestConnection() {
            const ip = document.getElementById('esp32ip').value.trim();
            const port = document.getElementById('esp32port').value.trim();
            
            if (!ip || !port) {
                showStatus('enrollStatus', '⚠️ Vui lòng nhập IP và Port!', 'error');
                return;
            }

            localStorage.setItem('esp32ip', ip);
            localStorage.setItem('esp32port', port);
            
            const url = `http://${ip}:${port}`;
            
            showStatus('enrollStatus', '🔄 Đang kiểm tra kết nối...', 'info');
            
            try {
                // Thêm timeout cho fetch
                const controller = new AbortController();
                const timeoutId = setTimeout(() => controller.abort(), 3000); // 3 giây
                
                const response = await fetch(`${url}/status`, { signal: controller.signal });
                clearTimeout(timeoutId);

                if (response.ok) {
                    const data = await response.json();
                    if (data.status === 'ok') {
                        showStatus('enrollStatus', '✅ Kết nối thành công với ESP32-CAM!', 'success');
                        refreshFaceList(); 
                    } else {
                        showStatus('enrollStatus', '⚠️ ESP32 báo lỗi!', 'error');
                    }
                } else {
                    showStatus('enrollStatus', `❌ Lỗi HTTP: ${response.status}`, 'error');
                }
            } catch (error) {
                console.error('Test connection error:', error);
                if (error.name === 'AbortError') {
                    showStatus('enrollStatus', '❌ Không thể kết nối. Hết thời gian chờ (Timeout)!', 'error');
                } else {
                    showStatus('enrollStatus', '❌ Không thể kết nối. Kiểm tra IP, Port, WiFi & CORS!', 'error');
                }
            }
        }

        async function enrollFace() {
            const userName = document.getElementById('newUserName').value.trim();
            const url = getESP32URL();
            if (!url) return;
            
            if (!userName) {
                showStatus('enrollStatus', '⚠️ Vui lòng nhập tên người dùng!', 'error');
                return;
            }
            
            showStatus('enrollStatus', '📸 Đang chụp... Vui lòng giữ yên!', 'info');
            
            try {
                const controller = new AbortController();
                const timeoutId = setTimeout(() => controller.abort(), 10000); // 10 giây cho enroll
                
                const response = await fetch(`${url}/enroll?name=${encodeURIComponent(userName)}`, { signal: controller.signal });
                clearTimeout(timeoutId);

                const data = await response.json();
                
                if (data.success) {
                    showStatus('enrollStatus', `✅ Đã thêm khuôn mặt "${userName}" (ID: ${data.id})!`, 'success');
                    document.getElementById('newUserName').value = '';
                    refreshFaceList(); // Tải lại danh sách
                } else {
                    showStatus('enrollStatus', '❌ Lỗi: Không thể thêm khuôn mặt. (Có thể đã hết bộ nhớ).', 'error');
                }
            } catch (error) {
                console.error('Enroll error:', error);
                 if (error.name === 'AbortError') {
                    showStatus('enrollStatus', '❌ Hết thời gian chờ! ESP32 không phản hồi.', 'error');
                } else {
                    showStatus('enrollStatus', '❌ Lỗi khi gửi yêu cầu. ESP32 không phản hồi.', 'error');
                }
            }
        }

        function renderFaceList(faceDatabase) {
            const listElement = document.getElementById('faceList');
            if (!faceDatabase || faceDatabase.length === 0) {
                listElement.innerHTML = '<p style="color: var(--text-muted); text-align: center; grid-column: 1 / -1;">Chưa có khuôn mặt nào được lưu</p>';
                return;
            }
            listElement.innerHTML = faceDatabase.map(face => `
                <div class="face-item">
                    <div class="face-item-header">
                        <div class="icon">
                            <!-- SVG Icon: User -->
                            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>
                        </div>
                        <span class="name">${face.name}</span>
                    </div>
                    <p>ID: ${face.id}</p>
                    <div class="face-actions">
                        <button class="btn btn-danger" onclick="deleteFace(${face.id})">
                            <!-- SVG Icon: Trash -->
                            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"></path><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"></path><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"></path></svg>
                            Xóa
                        </button>
                    </div>
                </div>
            `).join('');
        }

        async function deleteFace(id) {
            const url = getESP32URL();
            if (!url) return;
            
            if (!confirm(`Bạn có chắc muốn xóa khuôn mặt ID: ${id}?`)) return;
            
            try {
                const response = await fetch(`${url}/delete?id=${id}`);
                const data = await response.json();
                
                if (data.success) {
                    showStatus('enrollStatus', `✅ Đã xóa khuôn mặt ID: ${id}!`, 'success');
                    refreshFaceList(); // Tải lại danh sách
                } else {
                    showStatus('enrollStatus', '❌ Lỗi: Không thể xóa khuôn mặt.', 'error');
                }
            } catch (error) {
                console.error('Delete error:', error);
                showStatus('enrollStatus', '❌ Lỗi khi gửi yêu cầu xóa.', 'error');
            }
        }

        async function deleteAllFaces() {
            const url = getESP32URL();
            if (!url) return;

            if (!confirm('⚠️ XÓA TẤT CẢ khuôn mặt? Hành động này không thể hoàn tác!')) return;
            
            try {
                const response = await fetch(`${url}/deleteall`);
                const data = await response.json();
                
                if (data.success) {
                    showStatus('enrollStatus', '✅ Đã xóa tất cả khuôn mặt!', 'success');
                    renderFaceList([]); // Xóa danh sách trên UI
                } else {
                    showStatus('enrollStatus', '❌ Lỗi: Không thể xóa tất cả.', 'error');
                }
            } catch (error) {
                console.error('Delete all error:', error);
                showStatus('enrollStatus', '❌ Lỗi khi gửi yêu cầu xóa.', 'error');
            }
        }

        async function refreshFaceList() {
            const url = getESP32URL();
            if (!url) return;

            showStatus('enrollStatus', '🔄 Đang tải danh sách...', 'info');
            try {
                const response = await fetch(`${url}/list`);
                const data = await response.json();
                renderFaceList(data); 
                showStatus('enrollStatus', '✅ Đã làm mới danh sách!', 'success');
            } catch (error) {
                console.error('Refresh list error:', error);
                showStatus('enrollStatus', '❌ Lỗi khi tải danh sách.', 'error');
                renderFaceList([]); 
            }
        }

        function goToUnlockPage() {
            const url = getESP32URL();
            if (!url) return;
            
            localStorage.setItem('esp32ip', document.getElementById('esp32ip').value.trim());
            localStorage.setItem('esp32port', document.getElementById('esp32port').value.trim());
            window.open('unlock.html', '_blank');
        }

        window.addEventListener('load', () => {
            const ip = localStorage.getItem('esp32ip');
            const port = localStorage.getItem('esp32port');
            if (ip) document.getElementById('esp32ip').value = ip;
            if (port) document.getElementById('esp32port').value = port;
            
            if(ip && port) {
                saveAndTestConnection();
            }
        });
    </script>
</body>
</html>


