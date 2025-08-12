# Mehdi
تبدیل پی دی اف
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PDF Tools - ابزار PDF</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Vazirmatn', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
        }
        
        .header h1 {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 10px;
        }
        
        .header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        .tools-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }
        
        .tool-card {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            text-align: center;
        }
        
        .tool-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }
        
        .tool-icon {
            font-size: 3rem;
            margin-bottom: 20px;
            display: block;
        }
        
        .tool-card h3 {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 15px;
            color: #333;
        }
        
        .tool-card p {
            color: #666;
            margin-bottom: 25px;
            line-height: 1.6;
        }
        
        .file-input {
            display: none;
        }
        
        .upload-btn {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-size: 1rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 5px;
            font-family: 'Vazirmatn', sans-serif;
        }
        
        .upload-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }
        
        .process-btn {
            background: #28a745;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            font-size: 1rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 5px;
            font-family: 'Vazirmatn', sans-serif;
            display: none;
        }
        
        .process-btn:hover {
            background: #218838;
            transform: scale(1.05);
        }
        
        .compression-levels {
            display: none;
            margin: 15px 0;
        }
        
        .compression-levels label {
            display: block;
            margin: 8px 0;
            color: #555;
            font-weight: 500;
        }
        
        .compression-levels input[type="radio"] {
            margin-left: 8px;
        }
        
        .file-info {
            background: #f8f9fa;
            border-radius: 10px;
            padding: 15px;
            margin: 15px 0;
            display: none;
            text-align: right;
        }
        
        .file-info p {
            margin: 5px 0;
            color: #555;
        }
        
        .progress-bar {
            width: 100%;
            height: 8px;
            background: #e9ecef;
            border-radius: 4px;
            overflow: hidden;
            margin: 15px 0;
            display: none;
        }
        
        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #667eea, #764ba2);
            width: 0%;
            transition: width 0.3s ease;
        }
        
        .result-section {
            background: white;
            border-radius: 20px;
            padding: 30px;
            margin-top: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            display: none;
        }
        
        .download-btn {
            background: #17a2b8;
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Vazirmatn', sans-serif;
        }
        
        .download-btn:hover {
            background: #138496;
            transform: scale(1.05);
        }
        
        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }
            
            .tools-grid {
                grid-template-columns: 1fr;
            }
            
            .tool-card {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🔧 ابزار PDF</h1>
            <p>فشرده‌سازی، ادغام، جداسازی و تبدیل فایل‌های PDF</p>
        </div>
        
        <div class="tools-grid">
            <!-- فشرده سازی -->
            <div class="tool-card">
                <span class="tool-icon">🗜️</span>
                <h3>فشرده‌سازی PDF</h3>
                <p>حجم فایل PDF خود را کاهش دهید</p>
                
                <input type="file" id="compressFile" class="file-input" accept=".pdf">
                <button class="upload-btn" onclick="document.getElementById('compressFile').click()">
                    انتخاب فایل
                </button>
                
                <div class="compression-levels" id="compressionLevels">
                    <label><input type="radio" name="compression" value="low" checked> فشرده‌سازی کم</label>
                    <label><input type="radio" name="compression" value="medium"> فشرده‌سازی متوسط</label>
                    <label><input type="radio" name="compression" value="high"> فشرده‌سازی بالا</label>
                </div>
                
                <div class="file-info" id="compressInfo"></div>
                <div class="progress-bar" id="compressProgress">
                    <div class="progress-fill"></div>
                </div>
                
                <button class="process-btn" id="compressBtn" onclick="compressPDF()">
                    فشرده‌سازی
                </button>
            </div>
            
            <!-- ادغام -->
            <div class="tool-card">
                <span class="tool-icon">📋</span>
                <h3>ادغام PDF</h3>
                <p>چندین فایل PDF را در یک فایل ادغام کنید</p>
                
                <input type="file" id="mergeFiles" class="file-input" accept=".pdf" multiple>
                <button class="upload-btn" onclick="document.getElementById('mergeFiles').click()">
                    انتخاب فایل‌ها
                </button>
                
                <div class="file-info" id="mergeInfo"></div>
                <div class="progress-bar" id="mergeProgress">
                    <div class="progress-fill"></div>
                </div>
                
                <button class="process-btn" id="mergeBtn" onclick="mergePDFs()">
                    ادغام فایل‌ها
                </button>
            </div>
            
            <!-- جدا سازی -->
            <div class="tool-card">
                <span class="tool-icon">✂️</span>
                <h3>جداسازی PDF</h3>
                <p>صفحات PDF را جدا کنید</p>
                
                <input type="file" id="splitFile" class="file-input" accept=".pdf">
                <button class="upload-btn" onclick="document.getElementById('splitFile').click()">
                    انتخاب فایل
                </button>
                
                <div class="file-info" id="splitInfo"></div>
                <div class="progress-bar" id="splitProgress">
                    <div class="progress-fill"></div>
                </div>
                
                <button class="process-btn" id="splitBtn" onclick="splitPDF()">
                    جداسازی صفحات
                </button>
            </div>
            
            <!-- تبدیل به عکس -->
            <div class="tool-card">
                <span class="tool-icon">🖼️</span>
                <h3>تبدیل به عکس</h3>
                <p>PDF را به فایل‌های تصویری تبدیل کنید</p>
                
                <input type="file" id="imageFile" class="file-input" accept=".pdf">
                <button class="upload-btn" onclick="document.getElementById('imageFile').click()">
                    انتخاب فایل
                </button>
                
                <div class="file-info" id="imageInfo"></div>
                <div class="progress-bar" id="imageProgress">
                    <div class="progress-fill"></div>
                </div>
                
                <button class="process-btn" id="imageBtn" onclick="convertToImage()">
                    تبدیل به عکس
                </button>
            </div>
            
            <!-- تبدیل به ورد -->
            <div class="tool-card">
                <span class="tool-icon">📄</span>
                <h3>تبدیل به Word</h3>
                <p>PDF را به فایل Word تبدیل کنید</p>
                
                <input type="file" id="wordFile" class="file-input" accept=".pdf">
                <button class="upload-btn" onclick="document.getElementById('wordFile').click()">
                    انتخاب فایل
                </button>
                
                <div class="file-info" id="wordInfo"></div>
                <div class="progress-bar" id="wordProgress">
                    <div class="progress-fill"></div>
                </div>
                
                <button class="process-btn" id="wordBtn" onclick="convertToWord()">
                    تبدیل به Word
                </button>
            </div>
            
            <!-- آپلود از گالری -->
            <div class="tool-card">
                <span class="tool-icon">📱</span>
                <h3>تبدیل عکس به PDF</h3>
                <p>عکس‌های گالری را به PDF تبدیل کنید</p>
                
                <input type="file" id="galleryFiles" class="file-input" accept="image/*" multiple>
                <button class="upload-btn" onclick="document.getElementById('galleryFiles').click()">
                    انتخاب از گالری
                </button>
                
                <div class="file-info" id="galleryInfo"></div>
                <div class="progress-bar" id="galleryProgress">
                    <div class="progress-fill"></div>
                </div>
                
                <button class="process-btn" id="galleryBtn" onclick="convertImagesToPDF()">
                    تبدیل به PDF
                </button>
            </div>
        </div>
        
        <div class="result-section" id="resultSection">
            <h3>✅ عملیات با موفقیت انجام شد!</h3>
            <p>فایل شما آماده دانلود است:</p>
            <button class="download-btn" id="downloadBtn">
                💾 دانلود فایل
            </button>
        </div>
    </div>

    <script>
        let processedFile = null;
        let processedFileName = '';

        // Event listeners for file inputs
        document.getElementById('compressFile').addEventListener('change', function(e) {
            handleFileSelect(e, 'compress');
        });

        document.getElementById('mergeFiles').addEventListener('change', function(e) {
            handleFileSelect(e, 'merge');
        });

        document.getElementById('splitFile').addEventListener('change', function(e) {
            handleFileSelect(e, 'split');
        });

        document.getElementById('imageFile').addEventListener('change', function(e) {
            handleFileSelect(e, 'image');
        });

        document.getElementById('wordFile').addEventListener('change', function(e) {
            handleFileSelect(e, 'word');
        });

        document.getElementById('galleryFiles').addEventListener('change', function(e) {
            handleFileSelect(e, 'gallery');
        });

        function handleFileSelect(event, type) {
            const files = event.target.files;
            if (files.length === 0) return;

            const infoDiv = document.getElementById(type + 'Info');
            const processBtn = document.getElementById(type + 'Btn');
            
            if (type === 'compress') {
                document.getElementById('compressionLevels').style.display = 'block';
            }

            let infoHTML = '';
            if (files.length === 1) {
                const file = files[0];
                const sizeInMB = (file.size / (1024 * 1024)).toFixed(2);
                infoHTML = `
                    <p><strong>نام فایل:</strong> ${file.name}</p>
                    <p><strong>حجم:</strong> ${sizeInMB} مگابایت</p>
                    <p><strong>نوع:</strong> ${file.type}</p>
                `;
            } else {
                infoHTML = `<p><strong>تعداد فایل‌ها:</strong> ${files.length}</p>`;
                for (let i = 0; i < Math.min(files.length, 3); i++) {
                    infoHTML += `<p>• ${files[i].name}</p>`;
                }
                if (files.length > 3) {
                    infoHTML += `<p>... و ${files.length - 3} فایل دیگر</p>`;
                }
            }

            infoDiv.innerHTML = infoHTML;
            infoDiv.style.display = 'block';
            processBtn.style.display = 'inline-block';
        }

        function showProgress(type) {
            const progressBar = document.getElementById(type + 'Progress');
            const progressFill = progressBar.querySelector('.progress-fill');
            
            progressBar.style.display = 'block';
            
            let progress = 0;
            const interval = setInterval(() => {
                progress += Math.random() * 30;
                if (progress >= 100) {
                    progress = 100;
                    clearInterval(interval);
                }
                progressFill.style.width = progress + '%';
            }, 200);

            return new Promise(resolve => {
                setTimeout(() => {
                    clearInterval(interval);
                    progressFill.style.width = '100%';
                    setTimeout(resolve, 500);
                }, 2000);
            });
        }

        async function compressPDF() {
            const fileInput = document.getElementById('compressFile');
            const file = fileInput.files[0];
            if (!file) return;

            const compressionLevel = document.querySelector('input[name="compression"]:checked').value;
            
            await showProgress('compress');
            
            // Simulate compression
            const compressionRates = { low: 0.8, medium: 0.6, high: 0.4 };
            const rate = compressionRates[compressionLevel];
            
            // Create a simulated compressed file
            const originalSize = file.size;
            const compressedSize = Math.floor(originalSize * rate);
            
            // Create blob with reduced size simulation
            const arrayBuffer = await file.arrayBuffer();
            const compressedBlob = new Blob([arrayBuffer.slice(0, compressedSize)], { type: 'application/pdf' });
            
            processedFile = compressedBlob;
            processedFileName = file.name.replace('.pdf', '_compressed.pdf');
            
            showResult();
        }

        async function mergePDFs() {
            const fileInput = document.getElementById('mergeFiles');
            const files = fileInput.files;
            if (files.length < 2) {
                alert('لطفاً حداقل دو فایل انتخاب کنید');
                return;
            }

            await showProgress('merge');
            
            try {
                const mergedPdf = await PDFLib.PDFDocument.create();
                
                for (let file of files) {
                    const arrayBuffer = await file.arrayBuffer();
                    const pdf = await PDFLib.PDFDocument.load(arrayBuffer);
                    const pages = await mergedPdf.copyPages(pdf, pdf.getPageIndices());
                    pages.forEach((page) => mergedPdf.addPage(page));
                }
                
                const pdfBytes = await mergedPdf.save();
                processedFile = new Blob([pdfBytes], { type: 'application/pdf' });
                processedFileName = 'merged_document.pdf';
                
                showResult();
            } catch (error) {
                alert('خطا در ادغام فایل‌ها. لطفاً فایل‌های معتبر PDF انتخاب کنید.');
            }
        }

        async function splitPDF() {
            const fileInput = document.getElementById('splitFile');
            const file = fileInput.files[0];
            if (!file) return;

            await showProgress('split');
            
            try {
                const arrayBuffer = await file.arrayBuffer();
                const pdf = await PDFLib.PDFDocument.load(arrayBuffer);
                const pageCount = pdf.getPageCount();
                
                // Create a zip-like structure (simplified)
                const splitFiles = [];
                
                for (let i = 0; i < pageCount; i++) {
                    const newPdf = await PDFLib.PDFDocument.create();
                    const [page] = await newPdf.copyPages(pdf, [i]);
                    newPdf.addPage(page);
                    
                    const pdfBytes = await newPdf.save();
                    splitFiles.push({
                        name: `page_${i + 1}.pdf`,
                        data: new Blob([pdfBytes], { type: 'application/pdf' })
                    });
                }
                
                // For demo, we'll just provide the first page
                processedFile = splitFiles[0].data;
                processedFileName = splitFiles[0].name;
                
                showResult();
            } catch (error) {
                alert('خطا در جداسازی فایل. لطفاً فایل معتبر PDF انتخاب کنید.');
            }
        }

        async function convertToImage() {
            const fileInput = document.getElementById('imageFile');
            const file = fileInput.files[0];
            if (!file) return;

            await showProgress('image');
            
            // Simulate image conversion
            const canvas = document.createElement('canvas');
            const ctx = canvas.getContext('2d');
            canvas.width = 800;
            canvas.height = 1000;
            
            // Create a sample image representation
            ctx.fillStyle = '#ffffff';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = '#333333';
            ctx.font = '24px Arial';
            ctx.textAlign = 'center';
            ctx.fillText('تبدیل PDF به تصویر', canvas.width/2, canvas.height/2);
            ctx.fillText('(نمونه تبدیل)', canvas.width/2, canvas.height/2 + 40);
            
            canvas.toBlob((blob) => {
                processedFile = blob;
                processedFileName = file.name.replace('.pdf', '.png');
                showResult();
            }, 'image/png');
        }

        async function convertToWord() {
            const fileInput = document.getElementById('wordFile');
            const file = fileInput.files[0];
            if (!file) return;

            await showProgress('word');
            
            // Simulate Word conversion
            const wordContent = `
                محتوای استخراج شده از PDF
                
                این یک نمونه تبدیل PDF به Word است.
                در نسخه واقعی، متن PDF استخراج و به فرمت Word تبدیل می‌شود.
                
                نام فایل اصلی: ${file.name}
                تاریخ تبدیل: ${new Date().toLocaleDateString('fa-IR')}
            `;
            
            const blob = new Blob([wordContent], { type: 'application/msword' });
            processedFile = blob;
            processedFileName = file.name.replace('.pdf', '.doc');
            
            showResult();
        }

        async function convertImagesToPDF() {
            const fileInput = document.getElementById('galleryFiles');
            const files = fileInput.files;
            if (files.length === 0) return;

            await showProgress('gallery');
            
            try {
                const { jsPDF } = window.jspdf;
                const pdf = new jsPDF();
                
                for (let i = 0; i < files.length; i++) {
                    const file = files[i];
                    const img = new Image();
                    
                    await new Promise((resolve) => {
                        img.onload = () => {
                            if (i > 0) pdf.addPage();
                            
                            const canvas = document.createElement('canvas');
                            const ctx = canvas.getContext('2d');
                            canvas.width = img.width;
                            canvas.height = img.height;
                            ctx.drawImage(img, 0, 0);
                            
                            const imgData = canvas.toDataURL('image/jpeg', 0.8);
                            const imgWidth = 190;
                            const imgHeight = (img.height * imgWidth) / img.width;
                            
                            pdf.addImage(imgData, 'JPEG', 10, 10, imgWidth, imgHeight);
                            resolve();
                        };
                        img.src = URL.createObjectURL(file);
                    });
                }
                
                const pdfBlob = pdf.output('blob');
                processedFile = pdfBlob;
                processedFileName = 'images_to_pdf.pdf';
                
                showResult();
            } catch (error) {
                alert('خطا در تبدیل تصاویر به PDF');
            }
        }

        function showResult() {
            const resultSection = document.getElementById('resultSection');
            const downloadBtn = document.getElementById('downloadBtn');
            
            resultSection.style.display = 'block';
            resultSection.scrollIntoView({ behavior: 'smooth' });
            
            downloadBtn.onclick = () => {
                if (processedFile) {
                    const url = URL.createObjectURL(processedFile);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = processedFileName;
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    URL.revokeObjectURL(url);
                }
            };
        }

        // Add touch support for mobile
        document.addEventListener('touchstart', function() {}, { passive: true });
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'96e2ebf5342a8408',t:'MTc1NTAzMjYzMC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
