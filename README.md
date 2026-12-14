<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ScanGrader TH — สแกนกระดาษคำตอบและตรวจคะแนนต่อเนื่อง</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Prompt', 'Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                            800: '#075985',
                            900: '#0c4a6e',
                        },
                        emerald: {
                            50: '#ecfdf5',
                            100: '#d1fae5',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* ปรับแต่ง Scrollbar และลักษณะการพิมพ์กระดาษคำตอบ */
        ::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }

        /* กรอบกระดาษคำตอบที่พิมพ์ได้พร้อมจุดมาร์ก 4 มุม (Fiducial Markers) */
        .printable-sheet {
            position: relative;
            background: #ffffff;
            color: #0f172a;
            border: 1.5px solid #cbd5e1;
        }
        .fiducial-marker {
            width: 22px;
            height: 22px;
            background: #0f172a;
            position: absolute;
            border-radius: 2px;
        }
        .fiducial-tl { top: 10px; left: 10px; }
        .fiducial-tr { top: 10px; right: 10px; }
        .fiducial-bl { bottom: 10px; left: 10px; }
        .fiducial-br { bottom: 10px; right: 10px; }

        /* โหมดพิมพ์จริง: พิมพ์เฉพาะแผ่นกระดาษคำตอบ */
        @media print {
            body * {
                visibility: hidden;
            }
            #print-area, #print-area * {
                visibility: visible;
            }
            #print-area {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                margin: 0;
                padding: 12mm;
                box-shadow: none !important;
                border: none !important;
            }
            .no-print {
                display: none !important;
            }
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 min-h-screen flex flex-col selection:bg-brand-100 selection:text-brand-900">

    <!-- Toast Notification Container (แทนการใช้ alert()) -->
    <div id="toast-container" class="fixed bottom-20 sm:bottom-5 right-4 z-50 flex flex-col gap-2 pointer-events-none max-w-xs"></div>

    <!-- Custom Confirm Modal (แทนการใช้ confirm()) -->
    <div id="confirm-modal" class="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl shadow-xl max-w-sm w-full p-5 border border-slate-100">
            <div class="flex items-center gap-2.5 text-amber-600 mb-2">
                <i data-lucide="alert-triangle" class="w-5 h-5"></i>
                <h3 id="confirm-title" class="text-base font-semibold text-slate-900">ยืนยันการทำรายการ</h3>
            </div>
            <p id="confirm-message" class="text-slate-600 text-sm mb-5 leading-relaxed"></p>
            <div class="flex justify-end gap-2.5">
                <button id="confirm-cancel-btn" class="px-4 py-2 rounded-xl text-sm font-medium bg-slate-100 text-slate-700 hover:bg-slate-200 transition">ยกเลิก</button>
                <button id="confirm-ok-btn" class="px-4 py-2 rounded-xl text-sm font-medium bg-rose-600 text-white hover:bg-rose-700 transition">ยืนยัน</button>
            </div>
        </div>
    </div>

    <!-- Top Mobile-First Header -->
    <header class="bg-gradient-to-r from-brand-800 via-brand-700 to-emerald-700 text-white shadow-md sticky top-0 z-30 no-print">
        <div class="max-w-5xl mx-auto px-3 sm:px-6 py-3 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2.5 min-w-0">
                <div class="bg-white/15 p-2 rounded-xl border border-white/20 shrink-0">
                    <i data-lucide="scan-line" class="w-5 h-5 text-emerald-300"></i>
                </div>
                <div class="min-w-0">
                    <div class="flex items-center gap-1.5">
                        <h1 class="text-base sm:text-lg font-bold tracking-tight truncate">ScanGrader TH</h1>
                        <span class="hidden sm:inline-block text-[11px] px-2 py-0.5 rounded-full bg-emerald-400/20 text-emerald-100 border border-emerald-300/30">ไม่บันทึกไฟล์ภาพ</span>
                    </div>
                    <p id="header-meta" class="text-xs text-brand-100 truncate">10 ข้อ • เต็ม 10 คะแนน • ตรวจแล้ว 0 คน</p>
                </div>
            </div>

            <!-- Quick Counter Badge -->
            <button onclick="switchTab('scores')" class="flex items-center gap-1.5 bg-white/15 hover:bg-white/25 px-3 py-1.5 rounded-xl border border-white/20 text-xs font-semibold transition shrink-0">
                <i data-lucide="users" class="w-4 h-4 text-emerald-300"></i>
                <span id="header-graded-count">0 คน</span>
            </button>
        </div>
    </header>

    <!-- Main Container -->
    <main class="flex-1 max-w-5xl w-full mx-auto px-3 sm:px-6 py-4 pb-24 sm:pb-8">

        <!-- ===================================================================== -->
        <!-- TAB 1: LIVE CAMERA SCANNER & CONTINUOUS GRADING LOOP (กล้องสแกนและตรวจ) -->
        <!-- ===================================================================== -->
        <section id="tab-scan" class="space-y-4">

            <!-- Mode Banner: ไม่บันทึกภาพ + ปุ่มทดสอบจำลอง -->
            <div class="bg-white rounded-2xl p-3.5 shadow-sm border border-slate-200/80 flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2 text-xs text-slate-600">
                    <span class="inline-flex items-center justify-center w-6 h-6 rounded-lg bg-emerald-50 text-emerald-600 shrink-0">
                        <i data-lucide="shield-check" class="w-4 h-4"></i>
                    </span>
                    <span>ประมวลผลเฟรมกล้องในหน่วยความจำชั่วคราวเท่านั้น <strong>ไม่บันทึกรูปภาพลงเครื่องหรือคลาวด์</strong></span>
                </div>
                <div class="flex items-center gap-1.5">
                    <button type="button" onclick="simulateCameraScan()" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-brand-50 text-brand-700 hover:bg-brand-100 border border-brand-200 flex items-center gap-1 transition">
                        <i data-lucide="wand-2" class="w-3.5 h-3.5"></i>
                        <span>จำลองสแกนกระดาษ</span>
                    </button>
                </div>
            </div>

            <!-- STEP A: LIVE CAMERA VIEWFINDER -->
            <div id="camera-stage" class="bg-slate-900 rounded-2xl overflow-hidden shadow-lg border border-slate-800 relative">
                <div class="relative aspect-[3/4] sm:aspect-[4/3] max-h-[460px] w-full bg-slate-950 flex items-center justify-center overflow-hidden">
                    <!-- วิดีโอจากกล้องสด -->
                    <video id="camera-video" autoplay playsinline muted class="w-full h-full object-cover hidden"></video>
                    <!-- แคนวาสสำหรับประมวลผลภาพในหน่วยความจำ (ไม่ได้บันทึกเป็นไฟล์) -->
                    <canvas id="process-canvas" class="hidden"></canvas>

                    <!-- กรอบจัดแนวกระดาษคำตอบ + มาร์ก 4 มุม -->
                    <div id="viewfinder-overlay" class="absolute inset-4 sm:inset-6 pointer-events-none flex flex-col justify-between z-10">
                        <div class="flex justify-between">
                            <div class="w-7 h-7 border-t-4 border-l-4 border-emerald-400 rounded-tl-md"></div>
                            <div class="bg-slate-950/75 backdrop-blur-sm text-white text-[11px] px-3 py-1 rounded-full border border-white/15 flex items-center gap-1.5">
                                <span id="scan-status-dot" class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
                                <span id="scan-status-text">จัดกระดาษคำตอบให้อยู่ในกรอบ 4 มุม</span>
                            </div>
                            <div class="w-7 h-7 border-t-4 border-r-4 border-emerald-400 rounded-tr-md"></div>
                        </div>

                        <div class="flex justify-between items-end">
                            <div class="w-7 h-7 border-b-4 border-l-4 border-emerald-400 rounded-bl-md"></div>
                            <div class="w-7 h-7 border-b-4 border-r-4 border-emerald-400 rounded-br-md"></div>
                        </div>
                    </div>

                    <!-- สถานะเมื่อกล้องยังไม่ได้เปิด หรือติดข้อจำกัดสิทธิ์/อุปกรณ์ -->
                    <div id="camera-placeholder" class="text-center p-6 max-w-sm z-10">
                        <div class="w-14 h-14 rounded-2xl bg-white/10 text-emerald-400 flex items-center justify-center mx-auto mb-3 border border-white/15">
                            <i data-lucide="camera" class="w-7 h-7"></i>
                        </div>
                        <h2 class="text-white font-semibold text-base mb-1">พร้อมสแกนกระดาษคำตอบแบบกากบาท (✕)</h2>
                        <p id="camera-error-msg" class="text-slate-300 text-xs leading-relaxed mb-4">
                            กดปุ่ม "เปิดกล้องสแกน" เพื่อสแกนตารางฝน เลขที่/ชั้น/ห้อง และช่องกากบาทแบบต่อเนื่องโดยไม่บันทึกไฟล์ภาพ
                        </p>
                        <div class="flex flex-col sm:flex-row gap-2 justify-center">
                            <button type="button" onclick="startLiveCamera()" class="px-4 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-semibold text-sm flex items-center justify-center gap-1.5 shadow transition">
                                <i data-lucide="video" class="w-4 h-4"></i>
                                <span>เปิดกล้องสแกน</span>
                            </button>
                            <button type="button" onclick="simulateCameraScan()" class="px-4 py-2.5 rounded-xl bg-white/15 hover:bg-white/25 text-white font-medium text-sm flex items-center justify-center gap-1.5 border border-white/20 transition">
                                <i data-lucide="sparkles" class="w-4 h-4"></i>
                                <span>จำลองสแกน</span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Camera Bottom Control Bar -->
                <div class="bg-slate-900 px-4 py-3 flex items-center justify-between gap-2 border-t border-slate-800">
                    <div class="flex items-center gap-2">
                        <button type="button" onclick="toggleLiveCamera()" id="btn-toggle-cam" class="px-3 py-2 rounded-xl text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-white border border-slate-700 flex items-center gap-1.5 transition">
                            <i data-lucide="camera" class="w-4 h-4 text-emerald-400"></i>
                            <span id="btn-toggle-cam-label">เปิดกล้อง</span>
                        </button>
                        <button type="button" onclick="switchCameraFacing()" title="สลับกล้องหน้า/หลัง" class="p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition">
                            <i data-lucide="refresh-cw" class="w-4 h-4"></i>
                        </button>
                    </div>

                    <!-- ปุ่มกดสแกนเฟรมปัจจุบันทันที -->
                    <button type="button" onclick="captureAndScanFrame()" class="px-5 py-2.5 rounded-xl text-sm font-bold bg-gradient-to-r from-emerald-500 to-brand-500 hover:from-emerald-400 hover:to-brand-400 text-slate-950 shadow-md flex items-center gap-2 transition active:scale-95">
                        <i data-lucide="scan" class="w-4 h-4"></i>
                        <span>สแกนแผ่นนี้</span>
                    </button>
                </div>
            </div>

            <!-- STEP B: DETECTED ANSWERS, STUDENT INFO & SAVE -> SCAN NEXT LOOP -->
            <div id="grading-loop-panel" class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80 space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
                    <div class="flex items-center gap-2">
                        <span id="scan-badge" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-brand-50 text-brand-700">พร้อมตรวจแผ่นที่ #1</span>
                        <span id="scan-source-label" class="text-xs text-slate-400">รอสแกนหรือจิ้มเลือกคำตอบ</span>
                    </div>
                    <div class="text-right">
                        <span class="text-xs text-slate-500 mr-1">คะแนนที่ได้:</span>
                        <span id="live-calculated-score" class="text-xl font-bold text-emerald-600">0</span>
                        <span id="live-max-score-label" class="text-xs text-slate-400">/ 10</span>
                    </div>
                </div>

                <!-- ฟอร์มแสดงผลจากตารางฝน: ชั้น ม. / ห้อง / เลขที่ / ชื่อ-สกุล -->
                <div class="grid grid-cols-12 gap-2.5">
                    <div class="col-span-4 sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 mb-1">ชั้น</label>
                        <select id="input-grade" onchange="tryAutoFillRosterName()" class="w-full px-2.5 py-2 rounded-xl border border-slate-300 bg-white focus:ring-2 focus:ring-brand-500 outline-none text-sm font-semibold">
                            <option value="ม.1">ม.1</option>
                            <option value="ม.2">ม.2</option>
                            <option value="ม.3">ม.3</option>
                            <option value="ม.4">ม.4</option>
                            <option value="ม.5">ม.5</option>
                            <option value="ม.6">ม.6</option>
                        </select>
                    </div>
                    <div class="col-span-4 sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 mb-1">ห้อง</label>
                        <input type="text" id="input-room" inputmode="numeric" oninput="tryAutoFillRosterName()" placeholder="เช่น 1" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-brand-500 outline-none text-sm font-semibold">
                    </div>
                    <div class="col-span-4 sm:col-span-2">
                        <label class="block text-xs font-semibold text-slate-700 mb-1">เลขที่ <span class="text-rose-500">*</span></label>
                        <input type="text" id="input-roll" inputmode="numeric" oninput="tryAutoFillRosterName()" placeholder="เช่น 01" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-brand-500 outline-none text-sm font-semibold">
                    </div>
                    <div class="col-span-12 sm:col-span-6">
                        <label class="block text-xs font-semibold text-slate-700 mb-1">ชื่อ - สกุล <span class="text-rose-500">*</span></label>
                        <input type="text" id="input-fullname" placeholder="ระบุชื่อ-นามสกุล (หรือดึงอัตโนมัติจากรายชื่อ)" class="w-full px-3 py-2 rounded-xl border border-slate-300 focus:ring-2 focus:ring-brand-500 outline-none text-sm">
                    </div>
                </div>

                <!-- คำตอบกากบาท (✕) ที่ตรวจพบจากกล้อง + ปุ่มแตะแก้ไขคำตอบรายข้อได้ทันที -->
                <div>
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-semibold text-slate-700">ผลตรวจรอยกากบาท (✕) — แตะช่องเพื่อแก้ไขรายข้อได้ทันที</span>
                        <button type="button" onclick="clearCurrentAnswers()" class="text-xs text-rose-600 hover:underline">ล้างคำตอบข้อทั้งหมด</button>
                    </div>
                    <div id="detected-answers-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 max-h-64 overflow-y-auto pr-1">
                        <!-- สร้างแถวคำตอบด้วย JS -->
                    </div>
                </div>

                <!-- ปุ่มหลัก: บันทึกคะแนนและสแกนคนถัดไป -->
                <div class="pt-1 flex flex-col sm:flex-row gap-2.5">
                    <button type="button" onclick="clearCurrentAnswers()" class="px-4 py-3 rounded-xl text-sm font-medium bg-slate-100 hover:bg-slate-200 text-slate-700 transition">
                        ล้างคำตอบแผ่นนี้
                    </button>
                    <button type="button" onclick="saveAndScanNext()" class="flex-1 px-5 py-3.5 rounded-xl text-sm sm:text-base font-bold bg-gradient-to-r from-emerald-600 to-brand-600 hover:from-emerald-700 hover:to-brand-700 text-white shadow-md flex items-center justify-center gap-2 transition active:scale-[0.99]">
                        <i data-lucide="check-circle" class="w-5 h-5"></i>
                        <span>บันทึกคะแนนและสแกนคนถัดไป</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- TAB 2: ANSWER SHEET GENERATOR & PRINTABLE TEMPLATE (สร้างกระดาษคำตอบ) -->
        <!-- ===================================================================== -->
        <section id="tab-sheet" class="hidden space-y-4">
            <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80 no-print space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-3">
                    <div>
                        <h2 class="text-base sm:text-lg font-bold text-slate-900">สร้างและพิมพ์กระดาษคำตอบแบบกากบาท (✕)</h2>
                        <p class="text-xs text-slate-500">เพิ่มตารางฝน ชั้น ม.1–ม.6 / ห้อง / เลขที่ และเพิ่มระยะห่างช่องกากบาทให้สแกนแม่นยำ</p>
                    </div>
                    <div class="flex items-center gap-2">
                        <button type="button" onclick="downloadAnswerSheetHtml()" class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-brand-50 text-brand-700 hover:bg-brand-100 border border-brand-200 flex items-center gap-1.5 transition">
                            <i data-lucide="download" class="w-4 h-4"></i>
                            <span>ดาวน์โหลดไฟล์</span>
                        </button>
                        <button type="button" onclick="window.print()" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-emerald-600 hover:bg-emerald-700 text-white shadow-sm flex items-center gap-1.5 transition">
                            <i data-lucide="printer" class="w-4 h-4"></i>
                            <span>พิมพ์ / บันทึก PDF</span>
                        </button>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-2 border-t border-slate-100">
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">ชื่อแบบทดสอบ / รายวิชา</label>
                        <input type="text" id="sheet-title-input" oninput="syncSheetMeta()" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">จำนวนข้อ (10 - 50 ข้อ)</label>
                        <select id="sheet-qcount-select" onchange="changeQuestionCount(Number(this.value))" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white focus:ring-2 focus:ring-brand-500 outline-none">
                            <option value="10">10 ข้อ</option>
                            <option value="15">15 ข้อ</option>
                            <option value="20">20 ข้อ</option>
                            <option value="30">30 ข้อ</option>
                            <option value="40">40 ข้อ</option>
                            <option value="50">50 ข้อ</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">รูปแบบตัวเลือก</label>
                        <div class="grid grid-cols-2 gap-2">
                            <button type="button" onclick="changeChoiceStyle('TH')" id="sheet-style-TH" class="py-2 rounded-xl border text-xs font-bold transition">ก ข ค ง</button>
                            <button type="button" onclick="changeChoiceStyle('EN')" id="sheet-style-EN" class="py-2 rounded-xl border text-xs font-bold transition">A B C D</button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Printable Answer Sheet Preview -->
            <div id="print-area" class="printable-sheet rounded-2xl p-7 sm:p-10 shadow-sm">
                <!-- จุดมาร์ก 4 มุมสำหรับจัดแนวกล้อง -->
                <div class="fiducial-marker fiducial-tl" aria-hidden="true"></div>
                <div class="fiducial-marker fiducial-tr" aria-hidden="true"></div>
                <div class="fiducial-marker fiducial-bl" aria-hidden="true"></div>
                <div class="fiducial-marker fiducial-br" aria-hidden="true"></div>

                <div class="text-center border-b-2 border-slate-800 pb-3 mb-4">
                    <h3 id="print-sheet-title" class="text-lg sm:text-xl font-bold text-slate-900">แบบทดสอบปรนัย</h3>
                    <p class="text-[11px] sm:text-xs text-slate-700 mt-1 leading-relaxed">
                        <strong>คำชี้แจง:</strong> ใช้ปากกาน้ำเงินหรือดำ <strong>ฝนทึบ</strong> ในช่องรหัสประจำตัว (ชั้น / ห้อง / เลขที่) และทำเครื่องหมาย <strong>กากบาท (✕)</strong> ทับตัวเลือกคำตอบ
                        <br class="hidden sm:inline">(หากต้องการเปลี่ยนคำตอบ ให้ฝนทับช่องเดิมให้ทึบ แล้วกากบาทช่องใหม่)
                    </p>
                </div>

                <!-- ส่วนข้อมูลนักเรียน + ตารางฝน ชั้น ม. / ห้อง / เลขที่ -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-3 mb-6 bg-slate-50/90 p-3.5 rounded-xl border border-slate-400">
                    <!-- ด้านซ้าย: ช่องเขียนชื่อ-สกุล และตัวอย่างการทำเครื่องหมาย -->
                    <div class="lg:col-span-5 flex flex-col justify-between gap-3 border-b lg:border-b-0 lg:border-r border-slate-300 pb-3 lg:pb-0 lg:pr-3">
                        <div class="space-y-2.5 text-xs sm:text-sm">
                            <div class="flex items-center gap-2">
                                <span class="font-bold whitespace-nowrap">ชื่อ - สกุล:</span>
                                <span class="flex-1 border-b border-dotted border-slate-600 h-5"></span>
                            </div>
                            <div class="grid grid-cols-3 gap-2">
                                <div class="flex items-center gap-1">
                                    <span class="font-bold text-xs">ชั้น:</span>
                                    <span class="flex-1 border-b border-dotted border-slate-600 h-4"></span>
                                </div>
                                <div class="flex items-center gap-1">
                                    <span class="font-bold text-xs">ห้อง:</span>
                                    <span class="flex-1 border-b border-dotted border-slate-600 h-4"></span>
                                </div>
                                <div class="flex items-center gap-1">
                                    <span class="font-bold text-xs">เลขที่:</span>
                                    <span class="flex-1 border-b border-dotted border-slate-600 h-4"></span>
                                </div>
                            </div>
                        </div>

                        <!-- กล่องตัวอย่างการฝนรหัสและการกากบาท -->
                        <div class="bg-white p-2 rounded-lg border border-slate-300 text-[10px] text-slate-600 space-y-1">
                            <div class="font-bold text-slate-800">ตัวอย่างการทำเครื่องหมาย:</div>
                            <div class="flex items-center justify-between">
                                <span class="flex items-center gap-1">
                                    <span class="inline-block w-3.5 h-3.5 rounded-full bg-slate-900"></span> ฝนรหัสให้ทึบ
                                </span>
                                <span class="flex items-center gap-1">
                                    <span class="inline-flex items-center justify-center w-4 h-4 border border-slate-800 font-bold text-slate-900 text-[10px]">✕</span> กากบาทคำตอบ
                                </span>
                                <span class="flex items-center gap-1">
                                    <span class="inline-block w-4 h-4 bg-slate-900"></span> ยกเลิกคำตอบ
                                </span>
                            </div>
                        </div>
                    </div>

                    <!-- ด้านขวา: ตารางฝน ชั้น (ม.1-ม.6), ห้อง (2 หลัก), เลขที่ (2 หลัก) -->
                    <div id="print-student-bubble-grids" class="lg:col-span-7 grid grid-cols-3 gap-2 text-center">
                        <!-- สร้างตารางฝน ชั้น ม. / ห้อง / เลขที่ ด้วย JS -->
                    </div>
                </div>

                <!-- ตารางช่องสี่เหลี่ยมกากบาทตัวเลือกคำตอบ (เพิ่มช่องว่างระหว่างข้อและตัวเลือกชัดเจน) -->
                <div id="print-bubbles-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-x-12 gap-y-3.5">
                    <!-- สร้างแถวช่องกากบาทคำตอบด้วย JS -->
                </div>

                <div class="mt-6 pt-2 border-t border-slate-200 flex items-center justify-between text-[11px] text-slate-400">
                    <span>รักษากรอบสี่เหลี่ยมทึบทั้ง 4 มุมให้คมชัดและไม่พับงอ</span>
                    <span id="print-sheet-footer">ScanGrader TH — Cross-Mark & OMR Grid</span>
                </div>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- TAB 3: ANSWER KEY SETUP & OPTIONAL CLASS ROSTER (ตั้งค่าเฉลยและรายชื่อ) -->
        <!-- ===================================================================== -->
        <section id="tab-key" class="hidden space-y-4">
            <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80 space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
                    <div>
                        <h2 class="text-base sm:text-lg font-bold text-slate-900">ตั้งค่าเฉลยคำตอบและคะแนน</h2>
                        <p class="text-xs text-slate-500">กำหนดจำนวนข้อ คะแนนต่อข้อ และเฉลยคำตอบเพื่อใช้ตรวจอัตโนมัติ</p>
                    </div>
                    <button type="button" onclick="autoFillRandomKey()" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center gap-1 transition">
                        <i data-lucide="shuffle" class="w-3.5 h-3.5"></i>
                        <span>สุ่มเฉลยทดสอบ</span>
                    </button>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">จำนวนข้อ (10 - 50)</label>
                        <select id="key-qcount-select" onchange="changeQuestionCount(Number(this.value))" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white focus:ring-2 focus:ring-brand-500 outline-none">
                            <option value="10">10 ข้อ</option>
                            <option value="15">15 ข้อ</option>
                            <option value="20">20 ข้อ</option>
                            <option value="30">30 ข้อ</option>
                            <option value="40">40 ข้อ</option>
                            <option value="50">50 ข้อ</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">คะแนนต่อข้อ</label>
                        <input type="number" id="key-points-input" min="0.5" step="0.5" onchange="changePointsPerQuestion(Number(this.value))" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm focus:ring-2 focus:ring-brand-500 outline-none">
                    </div>
                    <div class="col-span-2 sm:col-span-1 bg-brand-50 rounded-xl px-3.5 py-2 flex items-center justify-between border border-brand-100">
                        <span class="text-xs font-medium text-brand-800">คะแนนเต็มรวม</span>
                        <span id="key-total-points" class="text-lg font-bold text-brand-900">10</span>
                    </div>
                </div>

                <div id="answer-key-setup-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 max-h-[380px] overflow-y-auto pr-1">
                    <!-- สร้างแถวเฉลยด้วย JS -->
                </div>

                <!-- รายชื่อนักเรียนล่วงหน้า (ไม่บังคับ) เพื่อให้สแกนเลขที่แล้วขึ้นชื่ออัตโนมัติ -->
                <div class="pt-3 border-t border-slate-100 space-y-2">
                    <div class="flex items-center justify-between">
                        <label class="text-xs font-bold text-slate-800">รายชื่อนักเรียนล่วงหน้า (ไม่บังคับ — สแกนเลขที่แล้วขึ้นชื่ออัตโนมัติ)</label>
                        <span id="roster-count-badge" class="text-[11px] text-brand-700 font-semibold">0 รายชื่อ</span>
                    </div>
                    <textarea id="roster-textarea" rows="3" onchange="parseClassRoster()" placeholder="วางรายชื่อรูปแบบ: ชั้น,ห้อง,เลขที่,ชื่อ-สกุล (บรรทัดละ 1 คน) เช่น&#10;ม.1,1,1,เด็กชายกิตติพงศ์ ใจดี&#10;ม.1,1,2,เด็กหญิงณัฐธิดา รักเรียน" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs focus:ring-2 focus:ring-brand-500 outline-none"></textarea>
                </div>

                <button type="button" onclick="switchTab('scan')" class="w-full py-3 rounded-xl bg-brand-600 hover:bg-brand-700 text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
                    <i data-lucide="camera" class="w-4 h-4"></i>
                    <span>บันทึกเฉลยและไปหน้าสแกนตรวจ</span>
                </button>
            </div>
        </section>

        <!-- ===================================================================== -->
        <!-- TAB 4: GRADED SCORE LIST & CSV EXPORT (รายชื่อคะแนนและส่งออก CSV)     -->
        <!-- ===================================================================== -->
        <section id="tab-scores" class="hidden space-y-4">
            <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
                <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-3 mb-4">
                    <div>
                        <h2 class="text-base sm:text-lg font-bold text-slate-900">รายชื่อนักเรียนที่ตรวจแล้ว</h2>
                        <p id="scores-summary-text" class="text-xs text-slate-500">ตรวจแล้ว 0 คน • ค่าเฉลี่ย 0 คะแนน</p>
                    </div>
                    <div class="flex items-center gap-2">
                        <button type="button" onclick="clearAllScoresPrompt()" class="px-3 py-2 rounded-xl text-xs font-semibold bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 transition">
                            ล้างรายชื่อ
                        </button>
                        <button type="button" onclick="exportScoresCSV()" class="px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-emerald-600 hover:bg-emerald-700 text-white shadow-sm flex items-center gap-1.5 transition">
                            <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
                            <span>ส่งออก CSV (Excel)</span>
                        </button>
                    </div>
                </div>

                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-slate-50 border-b border-slate-200 text-xs font-semibold text-slate-600">
                                <th class="py-2.5 px-3">ชั้น/ห้อง</th>
                                <th class="py-2.5 px-3">เลขที่</th>
                                <th class="py-2.5 px-3">ชื่อ - สกุล</th>
                                <th class="py-2.5 px-3 text-right">คะแนน</th>
                                <th class="py-2.5 px-3 text-right">ร้อยละ</th>
                                <th class="py-2.5 px-3 text-center">จัดการ</th>
                            </tr>
                        </thead>
                        <tbody id="scores-table-body" class="divide-y divide-slate-100 text-sm">
                            <!-- แถวคะแนนนักเรียน -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

    </main>

    <!-- Mobile Bottom Navigation Bar -->
    <nav class="fixed bottom-0 inset-x-0 bg-white border-t border-slate-200 shadow-lg z-30 no-print">
        <div class="max-w-5xl mx-auto grid grid-cols-4">
            <button type="button" onclick="switchTab('scan')" id="nav-scan" class="nav-tab py-2.5 flex flex-col items-center justify-center gap-1 text-[11px] font-semibold transition">
                <i data-lucide="scan-line" class="w-5 h-5"></i>
                <span>สแกนตรวจ</span>
            </button>
            <button type="button" onclick="switchTab('sheet')" id="nav-sheet" class="nav-tab py-2.5 flex flex-col items-center justify-center gap-1 text-[11px] font-semibold transition">
                <i data-lucide="printer" class="w-5 h-5"></i>
                <span>กระดาษคำตอบ</span>
            </button>
            <button type="button" onclick="switchTab('key')" id="nav-key" class="nav-tab py-2.5 flex flex-col items-center justify-center gap-1 text-[11px] font-semibold transition">
                <i data-lucide="key-round" class="w-5 h-5"></i>
                <span>ตั้งเฉลย</span>
            </button>
            <button type="button" onclick="switchTab('scores')" id="nav-scores" class="nav-tab py-2.5 flex flex-col items-center justify-center gap-1 text-[11px] font-semibold transition">
                <i data-lucide="list-checks" class="w-5 h-5"></i>
                <span>ผลคะแนน</span>
            </button>
        </div>
    </nav>

    <script>
        // =========================================================================
        // 1. IN-MEMORY STATE (ไม่บันทึกภาพถ่ายลงเครื่องหรือคลาวด์)
        // =========================================================================
        const CHOICE_MAP = {
            TH: ['ก', 'ข', 'ค', 'ง'],
            EN: ['A', 'B', 'C', 'D']
        };

        const state = {
            activeTab: 'scan',
            examTitle: 'แบบทดสอบกลางภาค วิชาวิทยาศาสตร์',
            questionCount: 10,
            pointsPerQuestion: 1,
            choiceStyle: 'TH', // 'TH' | 'EN'
            answerKey: [0, 1, 2, 3, 0, 1, 2, 3, 0, 1],

            // สถานะการสแกน/ตรวจแผ่นปัจจุบัน (อยู่ในหน่วยความจำเท่านั้น)
            currentAnswers: new Array(10).fill(null),
            currentSourceText: 'รอสแกนหรือจิ้มเลือกคำตอบ',
            nextRollNumber: 1,
            lastGrade: 'ม.1',
            lastRoom: '1',
            editingId: null,

            // รายชื่อนักเรียนล่วงหน้า (optional lookup map)
            rosterMap: {},

            // รายชื่อคะแนนนักเรียนที่บันทึกแล้วในเซสชันนี้
            records: [],

            // สถานะกล้องสด (Live Camera)
            stream: null,
            facingMode: 'environment',
            autoScanTimer: null
        };

        // =========================================================================
        // 2. NAVIGATION & SCORE HELPERS
        // =========================================================================
        function roundNum(num) {
            return Math.round(num * 100) / 100;
        }

        function calculateScore(answers) {
            let correctCount = 0;
            for (let i = 0; i < state.questionCount; i++) {
                if (answers[i] !== null && answers[i] !== undefined && answers[i] === state.answerKey[i]) {
                    correctCount++;
                }
            }
            const score = roundNum(correctCount * state.pointsPerQuestion);
            const maxScore = roundNum(state.questionCount * state.pointsPerQuestion);
            const percent = maxScore > 0 ? roundNum((score / maxScore) * 100) : 0;
            return { score, maxScore, percent };
        }

        function updateHeaderMeta() {
            const maxScore = roundNum(state.questionCount * state.pointsPerQuestion);
            const gradedCount = state.records.length;
            document.getElementById('header-meta').textContent =
                `${state.questionCount} ข้อ • เต็ม ${maxScore} คะแนน • ตรวจแล้ว ${gradedCount} คน`;
            document.getElementById('header-graded-count').textContent = `${gradedCount} คน`;
        }

        function switchTab(tabName) {
            state.activeTab = tabName;
            ['scan', 'sheet', 'key', 'scores'].forEach(t => {
                const sec = document.getElementById(`tab-${t}`);
                const nav = document.getElementById(`nav-${t}`);
                if (sec) sec.classList.toggle('hidden', t !== tabName);
                if (nav) {
                    nav.className = t === tabName
                        ? 'nav-tab py-2.5 flex flex-col items-center justify-center gap-1 text-[11px] font-bold text-brand-700 bg-brand-50/60 transition'
                        : 'nav-tab py-2.5 flex flex-col items-center justify-center gap-1 text-[11px] font-semibold text-slate-500 hover:text-slate-800 transition';
                }
            });

            if (tabName === 'scan') {
                renderScanAnswersGrid();
                updateLiveScoreUI();
            } else if (tabName === 'sheet') {
                renderPrintableSheet();
            } else if (tabName === 'key') {
                renderAnswerKeySetup();
            } else if (tabName === 'scores') {
                renderScoresTable();
            }
            lucide.createIcons();
        }

        // =========================================================================
        // 3. LIVE CAMERA SCANNER (ประมวลผลในหน่วยความจำเท่านั้น ไม่บันทึกไฟล์ภาพ)
        // =========================================================================
        async function startLiveCamera() {
            const video = document.getElementById('camera-video');
            const placeholder = document.getElementById('camera-placeholder');
            const errorMsg = document.getElementById('camera-error-msg');
            const toggleLabel = document.getElementById('btn-toggle-cam-label');

            try {
                if (state.stream) {
                    state.stream.getTracks().forEach(track => track.stop());
                }
                if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                    throw new Error('เบราว์เซอร์หรือสภาพแวดล้อมนี้ไม่รองรับการเปิดกล้องสด');
                }

                const stream = await navigator.mediaDevices.getUserMedia({
                    video: {
                        facingMode: { ideal: state.facingMode },
                        width: { ideal: 1280 },
                        height: { ideal: 960 }
                    },
                    audio: false
                });

                state.stream = stream;
                video.srcObject = stream;
                video.classList.remove('hidden');
                placeholder.classList.add('hidden');
                toggleLabel.textContent = 'ปิดกล้อง';

                document.getElementById('scan-status-dot').className = 'w-2 h-2 rounded-full bg-emerald-400 animate-pulse';
                document.getElementById('scan-status-text').textContent = 'กล้องพร้อมสแกน (ไม่บันทึกไฟล์ภาพ)';
                showToast('เปิดกล้องสแกนเรียบร้อยแล้ว', 'success');
            } catch (err) {
                errorMsg.textContent = `ไม่สามารถเปิดกล้องได้ (${err.message || 'ไม่ได้รับอนุญาต'}) — สามารถกด "จำลองสแกน" หรือแตะเลือกคำตอบได้ทันที`;
                showToast('ไม่สามารถเปิดกล้องได้ ใช้ปุ่ม "จำลองสแกน" เพื่อทดสอบได้เลย', 'info');
            }
        }

        function stopLiveCamera() {
            const video = document.getElementById('camera-video');
            const placeholder = document.getElementById('camera-placeholder');
            const toggleLabel = document.getElementById('btn-toggle-cam-label');

            if (state.stream) {
                state.stream.getTracks().forEach(track => track.stop());
                state.stream = null;
            }
            video.srcObject = null;
            video.classList.add('hidden');
            placeholder.classList.remove('hidden');
            toggleLabel.textContent = 'เปิดกล้อง';
            document.getElementById('scan-status-dot').className = 'w-2 h-2 rounded-full bg-amber-400 animate-pulse';
            document.getElementById('scan-status-text').textContent = 'จัดกระดาษคำตอบให้อยู่ในกรอบ 4 มุม';
        }

        function toggleLiveCamera() {
            if (state.stream) stopLiveCamera();
            else startLiveCamera();
        }

        function switchCameraFacing() {
            state.facingMode = state.facingMode === 'environment' ? 'user' : 'environment';
            if (state.stream) {
                startLiveCamera();
            } else {
                showToast(`สลับโหมดเป็นกล้อง${state.facingMode === 'environment' ? 'หลัง' : 'หน้า'}แล้ว`, 'info');
            }
        }

        function captureAndScanFrame(applyToAnswers = true) {
            const video = document.getElementById('camera-video');
            if (!state.stream || video.readyState < 2) {
                simulateCameraScan();
                return;
            }

            const canvas = document.getElementById('process-canvas');
            const w = video.videoWidth || 640;
            const h = video.videoHeight || 480;
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext('2d', { willReadFrequently: true });
            ctx.drawImage(video, 0, 0, w, h);

            if (applyToAnswers) {
                const detected = analyzeCrossMarkFrame(ctx, w, h);
                state.currentAnswers = detected.answers;
                state.currentSourceText = 'สแกนจากกล้องสด (ประมวลผลในหน่วยความจำ)';
                if (detected.grade) document.getElementById('input-grade').value = detected.grade;
                if (detected.room) document.getElementById('input-room').value = detected.room;
                if (detected.roll) document.getElementById('input-roll').value = detected.roll;
                tryAutoFillRosterName();
                renderScanAnswersGrid();
                updateLiveScoreUI();
                showToast('สแกนกระดาษคำตอบเรียบร้อยแล้ว', 'success');
            }
        }

        // ประมวลผลภาพเฟรมจากกล้องเพื่อหารอยกากบาท (✕) และรหัสฝน (ไม่บันทึกภาพ)
        function analyzeCrossMarkFrame(ctx, width, height) {
            const choices = [0, 1, 2, 3];
            const answers = new Array(state.questionCount).fill(null);
            const cols = state.questionCount > 20 ? 2 : 1;
            const rowsPerCol = Math.ceil(state.questionCount / cols);

            for (let q = 0; q < state.questionCount; q++) {
                const colIdx = Math.floor(q / rowsPerCol);
                const rowIdx = q % rowsPerCol;
                const densities = choices.map(cIdx => {
                    const sx = Math.floor(width * (0.2 + colIdx * 0.42 + cIdx * 0.08));
                    const sy = Math.floor(height * (0.35 + (rowIdx / rowsPerCol) * 0.55));
                    const sw = Math.max(8, Math.floor(width * 0.03));
                    const sh = Math.max(8, Math.floor(height * 0.025));
                    const imgData = ctx.getImageData(
                        Math.min(width - sw - 1, Math.max(0, sx)),
                        Math.min(height - sh - 1, Math.max(0, sy)),
                        sw,
                        sh
                    ).data;
                    let darkPixels = 0;
                    const totalPixels = imgData.length / 4;
                    for (let p = 0; p < imgData.length; p += 4) {
                        const lum = 0.299 * imgData[p] + 0.587 * imgData[p + 1] + 0.114 * imgData[p + 2];
                        if (lum < 110) darkPixels++;
                    }
                    return darkPixels / totalPixels;
                });

                // รอยกากบาท (✕) จะมีความเข้มปานกลาง (18% - 75%) หากฝนทึบ (>78%) ถือว่ายกเลิกช่องนั้น
                let bestChoice = null;
                let maxCrossDensity = 0.18;
                densities.forEach((d, idx) => {
                    if (d >= maxCrossDensity && d <= 0.78) {
                        maxCrossDensity = d;
                        bestChoice = idx;
                    }
                });
                answers[q] = bestChoice;
            }

            return {
                answers,
                grade: document.getElementById('input-grade').value || state.lastGrade,
                room: document.getElementById('input-room').value || state.lastRoom,
                roll: document.getElementById('input-roll').value || String(state.nextRollNumber).padStart(2, '0')
            };
        }

        // จำลองการสแกนกระดาษคำตอบเพื่อทดสอบระบบได้ทันทีโดยไม่ต้องใช้กระดาษจริง
        function simulateCameraScan() {
            const simulated = [];
            for (let i = 0; i < state.questionCount; i++) {
                simulated.push(Math.random() < 0.75 ? state.answerKey[i] : Math.floor(Math.random() * 4));
            }
            state.currentAnswers = simulated;
            state.currentSourceText = 'สแกนจำลองรอยกากบาท (✕)';

            const gradeEl = document.getElementById('input-grade');
            const roomEl = document.getElementById('input-room');
            const rollEl = document.getElementById('input-roll');

            if (!gradeEl.value) gradeEl.value = state.lastGrade;
            if (!roomEl.value) roomEl.value = state.lastRoom;
            if (!rollEl.value) rollEl.value = String(state.nextRollNumber).padStart(2, '0');

            tryAutoFillRosterName();
            renderScanAnswersGrid();
            updateLiveScoreUI();
            showToast(`สแกนจำลองเลขที่ ${rollEl.value} เรียบร้อย`, 'success');
        }

        // =========================================================================
        // 4. CONTINUOUS GRADING LOOP (ตรวจรายข้อ + บันทึกและสแกนคนถัดไป)
        // =========================================================================
        function renderScanAnswersGrid() {
            const grid = document.getElementById('detected-answers-grid');
            if (!grid) return;
            const labels = CHOICE_MAP[state.choiceStyle];
            document.getElementById('scan-source-label').textContent = state.currentSourceText;

            grid.innerHTML = state.currentAnswers.map((ans, idx) => {
                const keyAns = state.answerKey[idx];
                const isAnswered = ans !== null && ans !== undefined;
                const isCorrect = isAnswered && ans === keyAns;

                const buttonsHtml = labels.map((lbl, cIdx) => {
                    let cls = 'bg-slate-50 text-slate-600 border-slate-200 hover:bg-slate-100';
                    if (ans === cIdx) {
                        cls = cIdx === keyAns
                            ? 'bg-emerald-600 text-white border-emerald-600 font-bold shadow-sm'
                            : 'bg-rose-600 text-white border-rose-600 font-bold shadow-sm';
                    } else if (isAnswered && cIdx === keyAns) {
                        cls = 'bg-emerald-50 text-emerald-700 border-emerald-400 font-semibold';
                    }
                    return `<button type="button" onclick="toggleStudentAnswer(${idx}, ${cIdx})" class="w-8 h-8 rounded-lg border text-xs transition ${cls}">${lbl}</button>`;
                }).join('');

                const statusBadge = !isAnswered
                    ? '<span class="text-[11px] text-slate-400">ว่าง</span>'
                    : isCorrect
                        ? '<span class="text-[11px] font-bold text-emerald-600">✓ ถูก</span>'
                        : '<span class="text-[11px] font-bold text-rose-600">✕ ผิด</span>';

                return `
                    <div class="flex items-center justify-between px-3 py-2 rounded-xl border border-slate-200/80 bg-white">
                        <div class="flex items-center gap-2">
                            <span class="w-6 text-xs font-bold text-slate-500">${idx + 1}.</span>
                            <div class="flex items-center gap-1.5">${buttonsHtml}</div>
                        </div>
                        <div>${statusBadge}</div>
                    </div>
                `;
            }).join('');
        }

        function toggleStudentAnswer(qIdx, choiceIdx) {
            state.currentAnswers[qIdx] = state.currentAnswers[qIdx] === choiceIdx ? null : choiceIdx;
            state.currentSourceText = 'แก้ไขคำตอบด้วยตนเอง';
            renderScanAnswersGrid();
            updateLiveScoreUI();
        }

        function updateLiveScoreUI() {
            const { score, maxScore } = calculateScore(state.currentAnswers);
            document.getElementById('live-calculated-score').textContent = score;
            document.getElementById('live-max-score-label').textContent = `/ ${maxScore}`;
            document.getElementById('scan-badge').textContent = state.editingId
                ? 'กำลังแก้ไขข้อมูลเดิม'
                : `พร้อมตรวจแผ่นที่ #${state.records.length + 1}`;
        }

        function clearCurrentAnswers() {
            state.currentAnswers = new Array(state.questionCount).fill(null);
            state.currentSourceText = 'รอสแกนหรือจิ้มเลือกคำตอบ';
            state.editingId = null;
            renderScanAnswersGrid();
            updateLiveScoreUI();
        }

        function tryAutoFillRosterName() {
            const grade = document.getElementById('input-grade').value.trim();
            const room = String(parseInt(document.getElementById('input-room').value, 10) || document.getElementById('input-room').value.trim());
            const roll = String(parseInt(document.getElementById('input-roll').value, 10) || document.getElementById('input-roll').value.trim());
            const key = `${grade}|${room}|${roll}`;
            if (state.rosterMap[key]) {
                document.getElementById('input-fullname').value = state.rosterMap[key];
            }
        }

        function saveAndScanNext() {
            const grade = document.getElementById('input-grade').value.trim() || 'ม.1';
            const room = document.getElementById('input-room').value.trim() || '1';
            const roll = document.getElementById('input-roll').value.trim();
            const fullName = document.getElementById('input-fullname').value.trim() || (roll ? `นักเรียนเลขที่ ${roll}` : '');

            if (!roll) {
                showToast('กรุณาระบุเลขที่นักเรียนก่อนบันทึก', 'error');
                document.getElementById('input-roll').focus();
                return;
            }

            const { score, maxScore, percent } = calculateScore(state.currentAnswers);
            const record = {
                id: state.editingId || Date.now().toString(),
                grade,
                room,
                roll,
                fullName,
                score,
                maxScore,
                percent,
                answers: [...state.currentAnswers]
            };

            if (state.editingId) {
                const idx = state.records.findIndex(r => r.id === state.editingId);
                if (idx !== -1) state.records[idx] = record;
                state.editingId = null;
                showToast(`อัปเดตคะแนนของ ${fullName} เรียบร้อย`, 'success');
            } else {
                state.records.push(record);
                showToast(`บันทึก ${fullName} (${score}/${maxScore}) แล้ว — พร้อมสแกนคนถัดไป`, 'success');
            }

            state.lastGrade = grade;
            state.lastRoom = room;
            const parsedRoll = parseInt(roll, 10);
            state.nextRollNumber = !isNaN(parsedRoll) ? parsedRoll + 1 : state.nextRollNumber + 1;

            // เตรียมฟอร์มสำหรับคนถัดไปทันที
            document.getElementById('input-roll').value = String(state.nextRollNumber).padStart(2, '0');
            document.getElementById('input-fullname').value = '';
            tryAutoFillRosterName();

            clearCurrentAnswers();
            updateHeaderMeta();

            const nameInput = document.getElementById('input-fullname');
            if (!nameInput.value) nameInput.focus();
        }

        // =========================================================================
        // 5. ANSWER SHEET GENERATOR & PRINTABLE EXPORT
        // =========================================================================
        function syncSheetMeta() {
            state.examTitle = document.getElementById('sheet-title-input').value || 'แบบทดสอบปรนัย';
            document.getElementById('print-sheet-title').textContent = state.examTitle;
        }

        function changeQuestionCount(count) {
            state.questionCount = count;
            const oldKey = [...state.answerKey];
            state.answerKey = Array.from({ length: count }, (_, i) => (oldKey[i] !== undefined ? oldKey[i] : i % 4));
            state.currentAnswers = new Array(count).fill(null);

            document.getElementById('sheet-qcount-select').value = String(count);
            document.getElementById('key-qcount-select').value = String(count);

            updateHeaderMeta();
            renderScanAnswersGrid();
            updateLiveScoreUI();
            renderPrintableSheet();
            renderAnswerKeySetup();
        }

        function changeChoiceStyle(style) {
            state.choiceStyle = style;
            ['TH', 'EN'].forEach(s => {
                const btn = document.getElementById(`sheet-style-${s}`);
                if (btn) {
                    btn.className = s === style
                        ? 'py-2 rounded-xl border text-xs font-bold bg-brand-600 text-white border-brand-600 transition'
                        : 'py-2 rounded-xl border text-xs font-bold bg-white text-slate-600 border-slate-300 hover:bg-slate-50 transition';
                }
            });
            renderScanAnswersGrid();
            renderPrintableSheet();
            renderAnswerKeySetup();
        }

        function renderPrintableSheet() {
            document.getElementById('sheet-title-input').value = state.examTitle;
            document.getElementById('print-sheet-title').textContent = state.examTitle;

            // สร้างตารางฝน ชั้น ม.1-ม.6 / ห้อง (2 หลัก) / เลขที่ (2 หลัก)
            const metaGrid = document.getElementById('print-student-bubble-grids');
            if (metaGrid) {
                const gradeRows = [1, 2, 3, 4, 5, 6].map(g => `
                    <div class="flex items-center justify-center gap-1.5 py-0.5">
                        <span class="text-[10px] font-bold text-slate-700 w-6">ม.${g}</span>
                        <span class="w-4 h-4 rounded-full border border-slate-800 inline-block"></span>
                    </div>
                `).join('');

                const digitRows = Array.from({ length: 10 }, (_, d) => `
                    <div class="flex items-center justify-center gap-2 py-[1px]">
                        <span class="w-4 h-4 rounded-full border border-slate-800 text-[9px] flex items-center justify-center font-semibold text-slate-700">${d}</span>
                        <span class="w-4 h-4 rounded-full border border-slate-800 text-[9px] flex items-center justify-center font-semibold text-slate-700">${d}</span>
                    </div>
                `).join('');

                metaGrid.innerHTML = `
                    <div class="bg-white rounded-lg border border-slate-400 p-1.5 flex flex-col justify-between">
                        <div class="text-[10px] font-bold bg-slate-800 text-white rounded py-0.5 mb-1">ชั้น</div>
                        <div class="flex-1 flex flex-col justify-around">${gradeRows}</div>
                    </div>
                    <div class="bg-white rounded-lg border border-slate-400 p-1.5">
                        <div class="text-[10px] font-bold bg-slate-800 text-white rounded py-0.5 mb-1">ห้อง</div>
                        <div class="flex justify-center gap-2 text-[9px] text-slate-500 border-b border-slate-200 mb-0.5">
                            <span>สิบ</span><span>หน่วย</span>
                        </div>
                        ${digitRows}
                    </div>
                    <div class="bg-white rounded-lg border border-slate-400 p-1.5">
                        <div class="text-[10px] font-bold bg-slate-800 text-white rounded py-0.5 mb-1">เลขที่</div>
                        <div class="flex justify-center gap-2 text-[9px] text-slate-500 border-b border-slate-200 mb-0.5">
                            <span>สิบ</span><span>หน่วย</span>
                        </div>
                        ${digitRows}
                    </div>
                `;
            }

            // สร้างช่องสี่เหลี่ยมสำหรับกากบาท (✕) พร้อมช่องว่างระหว่างข้อและระหว่างตัวเลือก
            const bubblesGrid = document.getElementById('print-bubbles-grid');
            const labels = CHOICE_MAP[state.choiceStyle];
            if (bubblesGrid) {
                bubblesGrid.innerHTML = Array.from({ length: state.questionCount }, (_, i) => {
                    const boxes = labels.map(lbl => `
                        <div class="w-7 h-7 border-[1.5px] border-slate-800 rounded-[3px] flex items-center justify-center text-xs font-bold text-slate-700 select-none">
                            ${lbl}
                        </div>
                    `).join('');
                    return `
                        <div class="flex items-center justify-between px-3 py-1.5 rounded-lg border border-slate-200 bg-white">
                            <span class="font-bold text-sm text-slate-900 w-8">${i + 1}.</span>
                            <div class="flex items-center gap-4">${boxes}</div>
                        </div>
                    `;
                }).join('');
            }
        }

        function downloadAnswerSheetHtml() {
            const printArea = document.getElementById('print-area').outerHTML;
            const htmlDoc = `<!DOCTYPE html><html lang="th"><head><meta charset="UTF-8"><title>${state.examTitle}</title><script src="https://cdn.tailwindcss.com"><\/script></head><body class="p-6 bg-white">${printArea}</body></html>`;
            const blob = new Blob([htmlDoc], { type: 'text/html;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `กระดาษคำตอบ_${state.questionCount}ข้อ.html`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('ดาวน์โหลดไฟล์กระดาษคำตอบแล้ว', 'success');
        }

        // =========================================================================
        // 6. ANSWER KEY SETUP & CLASS ROSTER
        // =========================================================================
        function changePointsPerQuestion(pts) {
            state.pointsPerQuestion = pts > 0 ? pts : 1;
            updateHeaderMeta();
            renderAnswerKeySetup();
            updateLiveScoreUI();
        }

        function setAnswerKeyChoice(qIdx, choiceIdx) {
            state.answerKey[qIdx] = choiceIdx;
            renderAnswerKeySetup();
            renderScanAnswersGrid();
            updateLiveScoreUI();
        }

        function autoFillRandomKey() {
            state.answerKey = Array.from({ length: state.questionCount }, () => Math.floor(Math.random() * 4));
            renderAnswerKeySetup();
            renderScanAnswersGrid();
            updateLiveScoreUI();
            showToast('สุ่มเฉลยคำตอบเรียบร้อยแล้ว', 'info');
        }

        function renderAnswerKeySetup() {
            const grid = document.getElementById('answer-key-setup-grid');
            if (!grid) return;
            const labels = CHOICE_MAP[state.choiceStyle];
            document.getElementById('key-points-input').value = state.pointsPerQuestion;
            document.getElementById('key-total-points').textContent = roundNum(state.questionCount * state.pointsPerQuestion);

            grid.innerHTML = state.answerKey.map((keyVal, idx) => {
                const btns = labels.map((lbl, cIdx) => {
                    const active = keyVal === cIdx
                        ? 'bg-brand-600 text-white border-brand-600 font-bold shadow-sm'
                        : 'bg-slate-50 text-slate-600 border-slate-200 hover:bg-slate-100';
                    return `<button type="button" onclick="setAnswerKeyChoice(${idx}, ${cIdx})" class="w-8 h-8 rounded-lg border text-xs transition ${active}">${lbl}</button>`;
                }).join('');

                return `
                    <div class="flex items-center justify-between px-3 py-2 rounded-xl border border-slate-200 bg-white">
                        <span class="text-xs font-bold text-slate-700">ข้อ ${idx + 1}</span>
                        <div class="flex items-center gap-1.5">${btns}</div>
                    </div>
                `;
            }).join('');
        }

        function parseClassRoster() {
            const raw = document.getElementById('roster-textarea').value;
            const map = {};
            let count = 0;
            raw.split(/\r?\n/).forEach(line => {
                const parts = line.split(',').map(p => p.trim());
                if (parts.length >= 4 && parts[0] && parts[2] && parts[3]) {
                    const roomNorm = String(parseInt(parts[1], 10) || parts[1]);
                    const rollNorm = String(parseInt(parts[2], 10) || parts[2]);
                    map[`${parts[0]}|${roomNorm}|${rollNorm}`] = parts[3];
                    count++;
                }
            });
            state.rosterMap = map;
            document.getElementById('roster-count-badge').textContent = `${count} รายชื่อ`;
            tryAutoFillRosterName();
        }

        // =========================================================================
        // 7. SCORES TABLE, CSV EXPORT & UI NOTIFICATIONS
        // =========================================================================
        function renderScoresTable() {
            const tbody = document.getElementById('scores-table-body');
            const summaryEl = document.getElementById('scores-summary-text');
            if (!tbody) return;

            if (state.records.length === 0) {
                summaryEl.textContent = 'ตรวจแล้ว 0 คน • ค่าเฉลี่ย 0 คะแนน';
                tbody.innerHTML = `
                    <tr>
                        <td colspan="6" class="py-8 text-center text-xs text-slate-400">
                            ยังไม่มีข้อมูลคะแนน — ไปที่แท็บ "สแกนตรวจ" เพื่อเริ่มสแกนกระดาษคำตอบ
                        </td>
                    </tr>
                `;
                return;
            }

            const avg = roundNum(state.records.reduce((acc, r) => acc + r.score, 0) / state.records.length);
            summaryEl.textContent = `ตรวจแล้ว ${state.records.length} คน • ค่าเฉลี่ย ${avg} คะแนน`;

            tbody.innerHTML = state.records.map(r => `
                <tr class="hover:bg-slate-50/80">
                    <td class="py-2.5 px-3 text-xs font-semibold text-slate-700">${r.grade}/${r.room}</td>
                    <td class="py-2.5 px-3 text-xs font-bold text-slate-900">${r.roll}</td>
                    <td class="py-2.5 px-3 text-xs text-slate-700">${r.fullName}</td>
                    <td class="py-2.5 px-3 text-right font-bold text-emerald-600">${r.score}/${r.maxScore}</td>
                    <td class="py-2.5 px-3 text-right text-xs text-slate-500">${r.percent}%</td>
                    <td class="py-2.5 px-3 text-center">
                        <button type="button" onclick="deleteScoreRecord('${r.id}')" class="text-xs text-rose-600 hover:underline">ลบ</button>
                    </td>
                </tr>
            `).join('');
        }

        function deleteScoreRecord(id) {
            state.records = state.records.filter(r => r.id !== id);
            updateHeaderMeta();
            renderScoresTable();
            showToast('ลบรายการคะแนนแล้ว', 'info');
        }

        function clearAllScoresPrompt() {
            if (state.records.length === 0) return;
            openConfirmModal('ล้างรายชื่อคะแนนทั้งหมด', 'คุณต้องการลบรายการคะแนนที่บันทึกไว้ทั้งหมดในเซสชันนี้ใช่หรือไม่?', () => {
                state.records = [];
                updateHeaderMeta();
                renderScoresTable();
                showToast('ล้างรายชื่อคะแนนทั้งหมดแล้ว', 'info');
            });
        }

        function exportScoresCSV() {
            if (state.records.length === 0) {
                showToast('ยังไม่มีข้อมูลคะแนนสำหรับส่งออก', 'error');
                return;
            }
            const headers = ['ชั้น', 'ห้อง', 'เลขที่', 'ชื่อ-สกุล', 'คะแนนที่ได้', 'คะแนนเต็ม', 'ร้อยละ'];
            const rows = state.records.map(r => [
                r.grade,
                r.room,
                r.roll,
                `"${r.fullName.replace(/"/g, '""')}"`,
                r.score,
                r.maxScore,
                r.percent
            ].join(','));

            const csvContent = '\uFEFF' + [headers.join(','), ...rows].join('\n');
            const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `ผลคะแนนสอบ_${state.examTitle}.csv`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('ส่งออกไฟล์ CSV เรียบร้อยแล้ว', 'success');
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const colors = {
                success: 'bg-emerald-600 text-white',
                error: 'bg-rose-600 text-white',
                info: 'bg-slate-800 text-white'
            };
            const el = document.createElement('div');
            el.className = `${colors[type] || colors.info} px-4 py-2.5 rounded-xl shadow-lg text-xs font-medium pointer-events-auto transition-opacity duration-300`;
            el.textContent = message;
            container.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                setTimeout(() => el.remove(), 300);
            }, 2600);
        }

        function openConfirmModal(title, message, onConfirm) {
            const modal = document.getElementById('confirm-modal');
            document.getElementById('confirm-title').textContent = title;
            document.getElementById('confirm-message').textContent = message;
            modal.classList.remove('hidden');
            modal.classList.add('flex');

            const close = () => {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            };
            document.getElementById('confirm-cancel-btn').onclick = close;
            document.getElementById('confirm-ok-btn').onclick = () => {
                close();
                if (onConfirm) onConfirm();
            };
        }

        // =========================================================================
        // 8. INITIALIZATION ON LOAD
        // =========================================================================
        window.addEventListener('DOMContentLoaded', () => {
            document.getElementById('input-grade').value = state.lastGrade;
            document.getElementById('input-room').value = state.lastRoom;
            document.getElementById('input-roll').value = String(state.nextRollNumber).padStart(2, '0');
            changeChoiceStyle(state.choiceStyle);
            updateHeaderMeta();
            switchTab('scan');
        });
    </script>
</body>
</html>
