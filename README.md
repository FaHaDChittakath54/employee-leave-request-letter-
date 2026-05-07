<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>سيد العود - طلب إجازة</title>
    
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/signature_pad@4.0.0/dist/signature_pad.umd.min.js"></script>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700&display=swap');

        :root {
            --primary: #1a237e;
            --gold: #b2945e;
            --bg: #f4f7f6;
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background-color: var(--bg);
            margin: 0;
            padding: 10px;
            direction: rtl;
        }

        /* تنسيق الهيدر العلوي */
        .brand-section {
            text-align: center;
            padding: 20px;
            background: white;
            margin-bottom: 20px;
            border-radius: 15px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .brand-logo-text {
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--primary);
            margin: 0;
            letter-spacing: 1px;
        }

        .brand-subtext {
            color: var(--gold);
            font-size: 1.1rem;
            margin-top: 5px;
            font-weight: bold;
        }

        .main-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 400px 1fr;
            gap: 25px;
        }

        @media (max-width: 950px) {
            .main-container { grid-template-columns: 1fr; }
        }

        .input-card {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            height: fit-content;
        }

        h2 { 
            color: var(--primary); 
            font-size: 1.3rem; 
            border-right: 5px solid var(--gold); 
            padding-right: 15px; 
            margin-bottom: 25px; 
        }

        .field { margin-bottom: 18px; }
        label { display: block; margin-bottom: 8px; font-weight: bold; font-size: 0.95rem; color: #333; }
        
        input, textarea, select {
            width: 100%;
            padding: 12px;
            border: 1.5px solid #e0e0e0;
            border-radius: 10px;
            font-family: 'Tajawal';
            font-size: 16px;
            box-sizing: border-box;
            transition: border-color 0.3s;
        }

        input:focus, select:focus { border-color: var(--primary); outline: none; }

        .row { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }

        .days-badge {
            background: #e8eaf6;
            color: var(--primary);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            font-weight: bold;
            margin-bottom: 20px;
            border: 1px solid #c5cae9;
        }

        .sig-container {
            border: 2px dashed #ccc;
            background: #fafafa;
            border-radius: 10px;
            position: relative;
            touch-action: none;
        }
        
        #sig-canvas { width: 100%; height: 150px; display: block; cursor: crosshair; }

        .actions { display: flex; flex-direction: column; gap: 12px; margin-top: 20px; }
        
        button {
            padding: 16px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            font-family: 'Tajawal';
            font-size: 1rem;
            transition: opacity 0.2s;
        }
        
        .btn-gen { background: var(--primary); color: white; }
        .btn-screenshot { background: #2e7d32; color: white; display: none; }
        .btn-clear { background: #f44336; color: white; font-size: 0.85rem; padding: 8px; margin-top: 8px; }

        /* تنسيق الخطاب المعاين */
        #preview-box {
            background: white;
            padding: 50px;
            border-radius: 4px;
            min-height: 800px;
            box-shadow: 0 0 20px rgba(0,0,0,0.05);
            position: relative;
            color: #222;
        }

        .letter-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            border-bottom: 3px solid var(--gold);
            padding-bottom: 20px;
            margin-bottom: 40px;
        }

        .letter-content { line-height: 2.2; text-align: justify; margin-top: 30px; font-size: 1.15rem; }
        .sig-img { width: 180px; border-bottom: 1px solid #000; margin-top: 10px; }
        .footer-line {
            position: absolute;
            bottom: 30px;
            left: 50px;
            right: 50px;
            text-align: center;
            font-size: 0.9rem;
            color: #777;
            border-top: 1px solid #eee;
            padding-top: 15px;
        }
    </style>
</head>
<body>

<div class="brand-section">
    <h1 class="brand-logo-text">سيد العود</h1>
    <div class="brand-subtext">SAYED ALOUD</div>
</div>

<div class="main-container">
    <div class="input-card">
        <h2>تفاصيل طلب الإجازة</h2>
        
        <div class="field">
            <label>اسم الموظف</label>
            <input type="text" id="name" placeholder="أدخل اسمك الثلاثي">
        </div>
        
        <div class="row">
            <div class="field">
                <label>الرقم الوظيفي</label>
                <input type="text" id="empID" placeholder="ID">
            </div>
            <div class="field">
                <label>الفرع</label>
                <select id="branch">
                    <option value="">-- اختر الفرع --</option>
                    <option value="فرع إبراء">فرع إبراء</option>
                    <option value="فرع سناو">فرع سناو</option>
                    <option value="فرع جعلان">فرع جعلان</option>
                    <option value="فرع بركاء">فرع بركاء</option>
                    <option value="فرع الخوض">فرع الخوض</option>
                    <option value="فرع البريمي">فرع البريمي</option>
                    <option value="فرع صحم">فرع صحم</option>
                    <option value="المتجر">المتجر</option>
                    <option value="بالجملة">بالجملة</option>
                </select>
            </div>
        </div>

        <div class="row">
            <div class="field">
                <label>من تاريخ</label>
                <input type="date" id="dateFrom">
            </div>
            <div class="field">
                <label>إلى تاريخ</label>
                <input type="date" id="dateTo">
            </div>
        </div>

        <div id="daysCountDisplay" class="days-badge">إجمالي المدة: 0 يوم</div>

        <div class="field">
            <label>السبب</label>
            <textarea id="reason" rows="2" placeholder="اذكر سبب الإجازة..."></textarea>
        </div>

        <div class="field">
            <label>التوقيع الإلكتروني</label>
            <div class="sig-container">
                <canvas id="sig-canvas"></canvas>
            </div>
            <button class="btn-clear" id="clearBtn" type="button">إعادة تعيين التوقيع</button>
        </div>

        <div class="actions">
            <button class="btn-gen" onclick="generateLetter()">توليد الخطاب الرسمي</button>
            <button class="btn-screenshot" id="shotBtn" onclick="takeScreenshot()">تحميل كصورة للواتساب</button>
        </div>
    </div>

    <div id="capture-area">
        <div id="preview-box">
            <div id="inner-content">
                <div style="text-align: center; color: #bbb; padding-top: 150px;">
                    <p>قم بتعبئة البيانات والتوقيع، ثم اضغط على "توليد الخطاب" لتظهر المعاينة هنا.</p>
                </div>
            </div>
        </div>
    </div>
</div>

<script>
    const canvas = document.getElementById('sig-canvas');
    let signaturePad;

    function initSignature() {
        const ratio = Math.max(window.devicePixelRatio || 1, 1);
        canvas.width = canvas.offsetWidth * ratio;
        canvas.height = canvas.offsetHeight * ratio;
        canvas.getContext("2d").scale(ratio, ratio);
        
        if (signaturePad) signaturePad.off();
        signaturePad = new SignaturePad(canvas, {
            backgroundColor: 'rgba(255, 255, 255, 0)',
            penColor: 'rgb(0, 0, 0)'
        });
    }

    window.addEventListener('load', initSignature);
    window.addEventListener('resize', initSignature);
    document.getElementById('clearBtn').addEventListener('click', () => signaturePad.clear());

    function calculateDays() {
        const d1Value = document.getElementById('dateFrom').value;
        const d2Value = document.getElementById('dateTo').value;
        if (d1Value && d2Value) {
            const d1 = new Date(d1Value);
            const d2 = new Date(d2Value);
            const diffTime = d2.getTime() - d1.getTime();
            const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24)) + 1;
            if (diffDays > 0) {
                document.getElementById('daysCountDisplay').innerText = `إجمالي المدة: ${diffDays} يوم`;
                return diffDays;
            }
        }
        document.getElementById('daysCountDisplay').innerText = `إجمالي المدة: 0 يوم`;
        return 0;
    }

    ['input', 'change'].forEach(evt => {
        document.getElementById('dateFrom').addEventListener(evt, calculateDays);
        document.getElementById('dateTo').addEventListener(evt, calculateDays);
    });

    function generateLetter() {
        const days = calculateDays();
        const branch = document.getElementById('branch').value;
        const name = document.getElementById('name').value;

        if (!name || !branch || days <= 0 || signaturePad.isEmpty()) {
            alert("يرجى إكمال كافة البيانات (الاسم، الفرع، التواريخ، والتوقيع)");
            return;
        }

        const data = {
            name: name,
            id: document.getElementById('empID').value || "غير مسجل",
            branch: branch,
            from: document.getElementById('dateFrom').value,
            to: document.getElementById('dateTo').value,
            reason: document.getElementById('reason').value || "ظروف خاصة",
            today: new Date().toLocaleDateString('ar-OM')
        };

        const sigImg = signaturePad.toDataURL();

        const template = `
            <div class="letter-header">
                <div>
                    <h1 style="margin:0; color: #1a237e; font-size: 2.2rem;">سيد العود</h1>
                    <div style="color: #b2945e; font-weight: bold; letter-spacing: 2px;">SAYED ALOUD</div>
                </div>
                <div style="text-align: left; font-weight: bold;">
                    التاريخ: ${data.today}
                </div>
            </div>

            <div style="margin-top: 20px;">
                <strong>الفاضل/ مدير الموارد البشرية المحترم</strong><br>
                <strong>فرع: ${data.branch}</strong>
            </div>
            
            <div class="letter-content">
                <h3 style="text-align: center; text-decoration: underline; margin-bottom: 30px;">الموضوع: طلب إجازة</h3>
                تحية طيبة وبعد،،<br><br>
                يرجى التكرم بالموافقة على طلب الإجازة الخاص بي، والمقرر أن تبدأ من تاريخ <strong>${data.from}</strong> وحتى تاريخ <strong>${data.to}</strong> 
                بإجمالي مدة قدرها <span style="color: #d32f2f; font-weight: bold;">(${days} يوم)</span>، وذلك نظراً لـ: ${data.reason}.
                <br><br>
                شاكراً لكم حسن تعاونكم الدائم.
            </div>

            <div style="margin-top: 50px;">
                وتفضلوا بقبول فائق الاحترام والتقدير،،<br><br>
                <strong>مقدم الطلب:</strong> ${data.name}<br>
                <strong>الرقم الوظيفي:</strong> ${data.id}<br><br>
                <strong>التوقيع:</strong><br>
                <img src="${sigImg}" class="sig-img">
            </div>
            
            <div class="footer-line">
                نموذج طلب إجازة رسمي - شركة سيد العود للعود والعطور
            </div>
        `;

        document.getElementById('inner-content').innerHTML = template;
        document.getElementById('shotBtn').style.display = 'block';
        window.scrollTo({ top: document.getElementById('capture-area').offsetTop, behavior: 'smooth' });
    }

    function takeScreenshot() {
        const element = document.getElementById('preview-box');
        html2canvas(element, { 
            scale: 3, 
            backgroundColor: "#ffffff",
            logging: false 
        }).then(canvas => {
            const link = document.createElement('a');
            link.download = `طلب_اجازة_${document.getElementById('name').value}.png`;
            link.href = canvas.toDataURL("image/png");
            link.click();
        });
    }
</script>

</body>
</html>
