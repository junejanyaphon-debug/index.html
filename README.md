<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BioAge - Organ Biological Age Tracker</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Kanit', sans-serif;
            background-color: #f0f4f8;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border-radius: 1.5rem;
            box-shadow: 0 8px 32px rgba(31, 38, 135, 0.07);
        }
        .organ-badge {
            transition: transform 0.3s ease;
        }
        .organ-badge:hover {
            transform: translateY(-5px);
        }
    </style>
</head>
<body class="p-4 md:p-8">

    <div class="max-w-5xl mx-auto">
        <!-- Header -->
        <header class="flex justify-between items-center mb-8">
            <div>
                <h1 class="text-3xl font-bold text-blue-900">BioAge Tracker</h1>
                <p class="text-gray-500 italic">"อายุอวัยวะของคุณ แก่กว่าตัวจริงหรือไม่?"</p>
            </div>
            <div class="text-right">
                <span class="block text-sm text-gray-400">อายุจริงของคุณ</span>
                <span id="display-real-age" class="text-2xl font-bold text-blue-600">35 ปี</span>
            </div>
        </header>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            
            <!-- Left Panel: Input Form -->
            <div class="lg:col-span-1 space-y-6">
                <div class="glass-card p-6">
                    <h2 class="text-xl font-semibold mb-4 flex items-center">
                        <svg class="w-6 h-6 mr-2 text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"></path></svg>
                        กรอกข้อมูลสุขภาพ
                    </h2>
                    
                    <div class="space-y-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700">อายุจริง (ปี)</label>
                            <input type="number" id="input-age" value="35" class="w-full mt-1 p-2 border rounded-lg focus:ring-2 focus:ring-blue-400 outline-none">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700">ค่าเอนไซม์ตับ (ALT/AST)</label>
                            <input type="range" id="input-liver" min="10" max="100" value="65" class="w-full accent-green-500">
                            <div class="flex justify-between text-xs text-gray-400"><span>ปกติ</span><span>เสี่ยง</span></div>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-1000">ชีพจรขณะพัก (BPM)</label>
                            <input type="number" id="input-heart" value="85" class="w-full mt-1 p-2 border rounded-lg focus:ring-2 focus:ring-red-400 outline-none">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700">ชั่วโมงการนอน (เฉลี่ย)</label>
                            <input type="number" id="input-sleep" value="5" class="w-full mt-1 p-2 border rounded-lg focus:ring-2 focus:ring-indigo-400 outline-none">
                        </div>
                        <button onclick="calculateAges()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 rounded-xl transition duration-300">
                            วิเคราะห์อายุอวัยวะ
                        </button>
                    </div>
                </div>

                <!-- Motivation Section -->
                <div class="glass-card p-6 bg-gradient-to-br from-green-50 to-emerald-50 border border-green-100">
                    <h3 class="text-green-800 font-bold mb-2 flex items-center">
                        ✨ พลังแห่งการเปลี่ยนแปลง
                    </h3>
                    <p class="text-sm text-green-700 mb-4">หากคุณหยุดดื่มแอลกอฮอล์และนอนครบ 8 ชม. วันนี้...</p>
                    <div class="bg-white p-3 rounded-lg shadow-sm mb-4">
                        <span class="text-xs text-gray-400">อายุตับจะเด็กลงภายใน 6 เดือน:</span>
                        <div class="text-2xl font-bold text-green-600">- <span id="recovery-rate">4.2</span> ปี</div>
                    </div>
                    <button onclick="simulateRecovery()" class="w-full text-xs font-semibold py-2 px-4 border border-green-500 text-green-600 rounded-lg hover:bg-green-500 hover:text-white transition">
                        จำลองสถานการณ์ลดอายุอวัยวะ
                    </button>
                </div>
            </div>

            <!-- Right Panel: Dashboard -->
            <div class="lg:col-span-2 space-y-6">
                <!-- Organ Summary Grid -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <!-- Liver -->
                    <div class="glass-card p-6 text-center organ-badge border-t-4 border-green-500">
                        <div class="text-4xl mb-2">🍀</div>
                        <h4 class="font-bold text-gray-700">อายุตับ</h4>
                        <div id="liver-age" class="text-3xl font-extrabold text-green-600">42</div>
                        <span class="text-xs text-gray-400 italic">ปี</span>
                    </div>
                    <!-- Heart -->
                    <div class="glass-card p-6 text-center organ-badge border-t-4 border-red-500">
                        <div class="text-4xl mb-2">❤️</div>
                        <h4 class="font-bold text-gray-700">อายุหัวใจ</h4>
                        <div id="heart-age" class="text-3xl font-extrabold text-red-600">45</div>
                        <span class="text-xs text-gray-400 italic">ปี</span>
                    </div>
                    <!-- Brain/Sleep -->
                    <div class="glass-card p-6 text-center organ-badge border-t-4 border-indigo-500">
                        <div class="text-4xl mb-2">🧠</div>
                        <h4 class="font-bold text-gray-700">อายุสมอง</h4>
                        <div id="brain-age" class="text-3xl font-extrabold text-indigo-600">38</div>
                        <span class="text-xs text-gray-400 italic">ปี</span>
                    </div>
                </div>

                <!-- Main Chart -->
                <div class="glass-card p-6">
                    <div class="flex justify-between items-center mb-6">
                        <h3 class="font-bold text-lg">แนวโน้มอายุอวัยวะ (6 เดือนข้างหน้า)</h3>
                        <div class="flex space-x-2">
                            <span class="flex items-center text-xs"><span class="w-3 h-3 bg-blue-400 rounded-full mr-1"></span>ตับ</span>
                            <span class="flex items-center text-xs"><span class="w-3 h-3 bg-red-400 rounded-full mr-1"></span>หัวใจ</span>
                        </div>
                    </div>
                    <div class="h-64">
                        <canvas id="ageTrendChart"></canvas>
                    </div>
                </div>

                <!-- Advice Box -->
                <div id="advice-box" class="glass-card p-6 bg-blue-900 text-white">
                    <h3 class="font-bold mb-2 flex items-center italic">
                        📢 คำแนะนำจาก BioAge AI:
                    </h3>
                    <p id="advice-text" class="text-blue-100 text-sm">
                        "ตับของคุณทำงานหนักเกินไปจากค่าเอนไซม์ที่สูง แนะนำให้ลดอาหารมันและแอลกอฮอล์ เพื่อลดอายุตับลง 3 ปี ภายในเดือนหน้า"
                    </p>
                </div>
            </div>
        </div>

        <footer class="mt-12 text-center text-gray-400 text-xs pb-8">
            * ข้อมูลนี้เป็นการคำนวณเบื้องต้นจากการจำลองทางสถิติ ไม่ใช่ผลตรวจทางการแพทย์โปรดปรึกษาแพทย์ผู้เชี่ยวชาญ
        </footer>
    </div>

    <script>
        let trendChart;

        function calculateAges() {
            const realAge = parseInt(document.getElementById('input-age').value);
            const liverScore = parseInt(document.getElementById('input-liver').value);
            const heartRate = parseInt(document.getElementById('input-heart').value);
            const sleepHours = parseInt(document.getElementById('input-sleep').value);

            // Mock Logic สำหรับคำนวณอายุอวัยวะ
            const calculatedLiverAge = realAge + (liverScore > 50 ? (liverScore - 40) / 4 : -2);
            const calculatedHeartAge = realAge + (heartRate > 75 ? (heartRate - 70) / 3 : -3);
            const calculatedBrainAge = realAge + (sleepHours < 7 ? (7 - sleepHours) * 2.5 : -1);

            // Update UI
            document.getElementById('display-real-age').innerText = realAge + ' ปี';
            animateValue('liver-age', calculatedLiverAge);
            animateValue('heart-age', calculatedHeartAge);
            animateValue('brain-age', calculatedBrainAge);

            // Update Recovery Rate Text
            const rate = ((calculatedLiverAge - realAge) * 0.4).toFixed(1);
            document.getElementById('recovery-rate').innerText = Math.max(0, rate);

            updateAdvice(calculatedLiverAge, realAge);
            updateChart(calculatedLiverAge, calculatedHeartAge);
        }

        function animateValue(id, value) {
            const obj = document.getElementById(id);
            const finalVal = Math.round(value);
            let curr = parseInt(obj.innerText) || 0;
            const step = finalVal > curr ? 1 : -1;
            
            const timer = setInterval(() => {
                if (curr === finalVal) clearInterval(timer);
                else {
                    curr += step;
                    obj.innerText = curr;
                }
            }, 30);
        }

        function updateAdvice(liverAge, realAge) {
            const adviceText = document.getElementById('advice-text');
            if (liverAge > realAge + 5) {
                adviceText.innerText = "ตับของคุณกำลัง 'แก่' กว่าตัวจริงอย่างชัดเจน! การดื่มน้ำเปล่าเพิ่มขึ้นและลดน้ำตาลจะช่วยกระบวนการ Detox ให้ตับกลับมาเป็นเด็กอีกครั้ง";
            } else {
                adviceText.innerText = "รักษาสุขภาพแบบนี้ต่อไป! หัวใจของคุณทำงานได้ดีเยี่ยม การเดินเร็ววันละ 15 นาที จะรักษาความเยาว์วัยนี้ไว้ได้นานขึ้น";
            }
        }

        function updateChart(liverStart, heartStart) {
            const ctx = document.getElementById('ageTrendChart').getContext('2d');
            
            const months = ['ปัจจุบัน', 'เดือนที่ 1', 'เดือนที่ 2', 'เดือนที่ 3', 'เดือนที่ 4', 'เดือนที่ 5', 'เป้าหมาย (6ด.)'];
            
            // ข้อมูลจำลองการลดลงของอายุอวัยวะ (เด็กลงเรื่อยๆ)
            const liverData = [liverStart, liverStart-0.5, liverStart-1.2, liverStart-2, liverStart-2.8, liverStart-3.5, liverStart-4.5];
            const heartData = [heartStart, heartStart-0.2, heartStart-0.5, heartStart-1, heartStart-1.5, heartStart-2, heartStart-2.8];

            if (trendChart) trendChart.destroy();

            trendChart = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: months,
                    datasets: [{
                        label: 'อายุตับ',
                        data: liverData,
                        borderColor: '#10b981',
                        backgroundColor: 'rgba(16, 185, 129, 0.1)',
                        fill: true,
                        tension: 0.4
                    }, {
                        label: 'อายุหัวใจ',
                        data: heartData,
                        borderColor: '#ef4444',
                        backgroundColor: 'rgba(239, 68, 68, 0.1)',
                        fill: true,
                        tension: 0.4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false }
                    },
                    scales: {
                        y: {
                            beginAtZero: false,
                            grid: { display: false }
                        },
                        x: {
                            grid: { display: false }
                        }
                    }
                }
            });
        }

        function simulateRecovery() {
            // โชว์ความล้ำด้วยการลดค่า input อัตโนมัติเพื่อแสดงผล
            document.getElementById('input-liver').value = 25;
            document.getElementById('input-sleep').value = 8;
            calculateAges();
            
            // แสดงข้อความความสำเร็จ
            const box = document.getElementById('advice-box');
            box.classList.add('bg-green-600');
            box.classList.remove('bg-blue-900');
            document.getElementById('advice-text').innerText = "เยี่ยมมาก! หากคุณรักษาวินัยแบบนี้ อายุตับและสมองของคุณจะลดลงสู่เกณฑ์ปกติในเวลาไม่นาน!";
            
            setTimeout(() => {
                box.classList.remove('bg-green-600');
                box.classList.add('bg-blue-900');
            }, 3000);
        }

        // Initial Load
        window.onload = () => {
            calculateAges();
        };
    </script>
</body>
</html>
