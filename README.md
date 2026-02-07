# Bitar-
هو موقع وتطبيق خاص بتقديم خدمات بيطرية في السودان
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>بيطرينا - الخدمات البيطرية في السودان</title>
    <style>
        /* أساسيات التصميم */
        :root {
            --primary-color: #2e7d32;
            --secondary-color: #7cb342;
            --accent-color: #ff8f00;
            --light-color: #f5f5f5;
            --dark-color: #1b5e20;
            --text-color: #333;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--light-color);
            color: var(--text-color);
            line-height: 1.6;
            padding-bottom: 70px;
        }
        
        /* الهيدر */
        header {
            background-color: var(--primary-color);
            color: white;
            padding: 15px;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-left: 10px;
        }
        
        /* التنقل */
        nav {
            background-color: var(--secondary-color);
            padding: 10px;
            position: sticky;
            top: 60px;
            z-index: 99;
        }
        
        .nav-list {
            display: flex;
            list-style: none;
            justify-content: space-around;
            overflow-x: auto;
            white-space: nowrap;
        }
        
        .nav-list li a {
            color: white;
            text-decoration: none;
            padding: 8px 15px;
            display: block;
            border-radius: 20px;
            transition: background-color 0.3s;
        }
        
        .nav-list li a.active, .nav-list li a:hover {
            background-color: var(--dark-color);
        }
        
        /* المحتوى الرئيسي */
        main {
            padding: 15px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .section {
            display: none;
            margin-bottom: 20px;
            background: white;
            border-radius: 8px;
            padding: 15px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .section.active {
            display: block;
        }
        
        .section-title {
            color: var(--primary-color);
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--secondary-color);
        }
        
        /* البطاقات */
        .card {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            margin-bottom: 15px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .card-header {
            background-color: var(--primary-color);
            color: white;
            padding: 10px 15px;
            font-weight: bold;
        }
        
        .card-body {
            padding: 15px;
        }
        
        /* الأدوية */
        .medicine-item {
            border-bottom: 1px solid #eee;
            padding: 10px 0;
        }
        
        .medicine-name {
            font-weight: bold;
            color: var(--primary-color);
        }
        
        .medicine-price {
            color: var(--accent-color);
            font-weight: bold;
        }
        
        /* نموذج البحث */
        .search-box {
            margin-bottom: 20px;
            position: relative;
        }
        
        .search-input {
            width: 100%;
            padding: 12px 20px;
            border: 1px solid #ddd;
            border-radius: 30px;
            font-size: 16px;
        }
        
        .search-button {
            position: absolute;
            left: 5px;
            top: 50%;
            transform: translateY(-50%);
            background: var(--primary-color);
            border: none;
            color: white;
            padding: 10px 15px;
            border-radius: 30px;
            cursor: pointer;
        }
        
        /* الفوتر */
        footer {
            background-color: var(--primary-color);
            color: white;
            text-align: center;
            padding: 15px;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
        
        /* أوفلين指示器 */
        .offline-indicator {
            position: fixed;
            bottom: 70px;
            left: 0;
            right: 0;
            background-color: #f44336;
            color: white;
            text-align: center;
            padding: 10px;
            display: none;
            z-index: 1000;
        }
        
        /* التحميل */
        .loading {
            text-align: center;
            padding: 20px;
            display: none;
        }
        
        /* responsive design */
        @media (max-width: 768px) {
            .nav-list {
                justify-content: flex-start;
            }
            
            .card {
                margin-bottom: 10px;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="header-content">
            <div class="logo">
                <i>🐄</i> بيطرينا
            </div>
            <div class="offline-mode" id="offlineMode">
                وضع عدم الاتصال
            </div>
        </div>
    </header>
    
    <nav>
        <ul class="nav-list">
            <li><a href="#home" class="nav-link active" data-section="home">الرئيسية</a></li>
            <li><a href="#medicines" class="nav-link" data-section="medicines">الأدوية</a></li>
            <li><a href="#education" class="nav-link" data-section="education">التوعية</a></li>
            <li><a href="#consultation" class="nav-link" data-section="consultation">استشارة بيطرية</a></li>
            <li><a href="#companies" class="nav-link" data-section="companies">شركات الأدوية</a></li>
        </ul>
    </nav>
    
    <div class="offline-indicator" id="offlineIndicator">
        أنت تعمل بدون اتصال بالإنترنت
    </div>
    
    <main>
        <section id="home" class="section active">
            <h2 class="section-title">مرحباً بك في بيطرينا</h2>
            
            <div class="card">
                <div class="card-header">خدماتنا</div>
                <div class="card-body">
                    <p>تطبيق بيطرينا يقدم مجموعة متكاملة من الخدمات البيطرية لمربي الماشية والدواجن والأسماك في السودان</p>
                    <ul>
                        <li>دليل شامل للأدوية البيطرية وطريقة استخدامها</li>
                        <li>توعية وإرشادات في تربية الحيوانات</li>
                        <li>استشارات بيطرية متخصصة</li>
                        <li>دليل لشركات الأدوية البيطرية ووكلائها</li>
                    </ul>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">نصائح سريعة</div>
                <div class="card-body">
                    <div class="medicine-item">
                        <div class="medicine-name">العناية بالدواجن في الطقس الحار</div>
                        <p>تأكد من توفير مياه شرب نظيفة وباردة ومناطق ظلال للدواجن خلال فترات الحر الشديد.</p>
                    </div>
                    <div class="medicine-item">
                        <div class="medicine-name">الوقاية من الأمراض</div>
                        <p>احرص على تطعيم الحيوانات بشكل دوري والحفاظ على نظافة أماكن التربية.</p>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="medicines" class="section">
            <h2 class="section-title">الأدوية البيطرية</h2>
            
            <div class="search-box">
                <input type="text" class="search-input" id="medicineSearch" placeholder="ابحث عن دواء...">
                <button class="search-button">بحث</button>
            </div>
            
            <div class="card">
                <div class="card-header">قائمة الأدوية</div>
                <div class="card-body">
                    <div class="medicine-item">
                        <div class="medicine-name">أموكسيسيلين بيطري</div>
                        <p><strong>الاستخدام:</strong> مضاد حيوي لعلاج الالتهابات البكتيرية</p>
                        <p><strong>الجرعة:</strong> 1 ملل لكل 10 كجم من وزن الحيوان مرة يومياً</p>
                        <p class="medicine-price">السعر: 5,000 جنيه سوداني</p>
                    </div>
                    
                    <div class="medicine-item">
                        <div class="medicine-name">ايفرمكتين</div>
                        <p><strong>الاستخدام:</strong> علاج الطفيليات الداخلية والخارجية</p>
                        <p><strong>الجرعة:</strong> 1 ملل لكل 50 كجم من وزن الحيوان</p>
                        <p class="medicine-price">السعر: 7,500 جنيه سوداني</p>
                    </div>
                    
                    <div class="medicine-item">
                        <div class="medicine-name">فيتامين أ د3 هـ</div>
                        <p><strong>الاستخدام:</strong> مكمل غذائي لتقوية المناعة وتحسين الخصوبة</p>
                        <p><strong>الجرعة:</strong> 1 ملل لكل 25 كجم من وزن الحيوان أسبوعياً</p>
                        <p class="medicine-price">السعر: 4,000 جنيه سوداني</p>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="education" class="section">
            <h2 class="section-title">التوعية والإرشاد</h2>
            
            <div class="card">
                <div class="card-header">تربية الماشية</div>
                <div class="card-body">
                    <p>نصائح لتربية الماشية بشكل صحي ومربح:</p>
                    <ul>
                        <li>توفير مياه شرب نظيفة بشكل دائم</li>
                        <li>التغذية المتوازنة حسب المرحلة العمرية</li>
                        <li>الوقاية من الأمراض بالتحصين الدوري</li>
                        <li>العناية بالنظافة العامة في حظائر التربية</li>
                    </ul>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">تربية الدواجن</div>
                <div class="card-body">
                    <p>إرشادات هامة لمربي الدواجن:</p>
                    <ul>
                        <li>التحكم في درجة الحرارة والتهوية في العنابر</li>
                        <li>البرنامج الوقائي للتحصين ضد الأمراض الشائعة</li>
                        <li>اختياع العلف المناسب لكل مرحلة عمرية</li>
                        <li>الاهتمام بنظافة المساقي والمعالف يومياً</li>
                    </ul>
                </div>
            </div>
            
            <div class="card">
                <div class="card-header">تربية الأسماك</div>
                <div class="card-body">
                    <p>نصائح لتربية الأسماك:</p>
                    <ul>
                        <li>مراقبة جودة الماء ونسبة الأكسجين بشكل منتظم</li>
                        <li>التغذية بعلف متوازن وبكميات مناسبة</li>
                        <li>الوقاية من الأمراض بالمضادات الحيوية المناسبة</li>
                        <li>التحكم في كثافة الأسماك في الأحواض</li>
                    </ul>
                </div>
            </div>
        </section>
        
        <section id="consultation" class="section">
            <h2 class="section-title">استشارة بيطرية</h2>
            
            <div class="card">
                <div class="card-header">اطلب استشارة</div>
                <div class="card-body">
                    <p>يمكنك التواصل مع أطباء بيطريين متخصصين للحصول على استشارة فورية:</p>
                    <div style="text-align: center; margin: 20px 0;">
                        <button style="background-color: var(--accent-color); color: white; border: none; padding: 12px 25px; border-radius: 5px; font-size: 16px;">
                            اتصال مع طبيب بيطري
                        </button>
                    </div>
                    <p>أو ارسل استشارتك كتابياً وسيتم الرد عليها خلال 24 ساعة:</p>
                    <form>
                        <div style="margin-bottom: 15px;">
                            <label>نوع الحيوان:</label>
                            <select style="width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 5px;">
                                <option>ماشية</option>
                                <option>دواجن</option>
                                <option>أسماك</option>
                                <option>حيوانات أليفة</option>
                            </select>
                        </div>
                        
                        <div style="margin-bottom: 15px;">
                            <label>وصف المشكلة:</label>
                            <textarea style="width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 5px; height: 100px;"></textarea>
                        </div>
                        
                        <button type="submit" style="background-color: var(--primary-color); color: white; border: none; padding: 12px 25px; border-radius: 5px; width: 100%; font-size: 16px;">
                            إرسال الاستشارة
                        </button>
                    </form>
                </div>
            </div>
        </section>
        
        <section id="companies" class="section">
            <h2 class="section-title">شركات الأدوية والوكلاء</h2>
            
            <div class="card">
                <div class="card-header">قائمة الشركات</div>
                <div class="card-body">
                    <div class="medicine-item">
                        <div class="medicine-name">شركة الدواجن السودانية</div>
                        <p><strong>التخصص:</strong> أدوية ومستلزمات الدواجن</p>
                        <p><strong>العنوان:</strong> الخرطوم، شارع الصناعة</p>
                        <p><strong>الهاتف:</strong> 0912345678</p>
                    </div>
                    
                    <div class="medicine-item">
                        <div class="medicine-name">شركة ريف للادوية البيطرية</div>
                        <p><strong>التخصص:</strong> أدوية الماشية والأغنام</p>
                        <p><strong>العنوان:</strong> الخرطوم بحري، منطقة الصناعات</p>
                        <p><strong>الهاتف:</strong> 0918765432</p>
                    </div>
                    
                    <div class="medicine-item">
                        <div class="medicine-name">مختبرات الأسماك السودانية</div>
                        <p><strong>التخصص:</strong> أدوية وعلف الأسماك</p>
                        <p><strong>العنوان:</strong> ولاية نهر النيل</p>
                        <p><strong>الهاتف:</strong> 0911223344</p>
                    </div>
                </div>
            </div>
        </section>
    </main>
    
    <footer>
        <p>بيطرينا - الخدمات البيطرية في السودان © 2023</p>
    </footer>

    <script>
        // التنقل بين الأقسام
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                
                // إزالة النشاط من جميع الروابط
                document.querySelectorAll('.nav-link').forEach(l => l.classList.remove('active'));
                // إضافة النشاط للرابط الحالي
                this.classList.add('active');
                
                // إخفاء جميع الأقسام
                document.querySelectorAll('.section').forEach(section => {
                    section.classList.remove('active');
                });
                
                // إظهار القسم المحدد
                const sectionId = this.getAttribute('data-section');
                document.getElementById(sectionId).classList.add('active');
            });
        });
        
        // كشف حالة الاتصال بالإنترنت
        window.addEventListener('online', function() {
            document.getElementById('offlineIndicator').style.display = 'none';
            document.getElementById('offlineMode').textContent = '';
        });
        
        window.addEventListener('offline', function() {
            document.getElementById('offlineIndicator').style.display = 'block';
            document.getElementById('offlineMode').textContent = 'وضع عدم الاتصال';
        });
        
        // التحقق الأولي من حالة الاتصال
        if (!navigator.onLine) {
            document.getElementById('offlineIndicator').style.display = 'block';
            document.getElementById('offlineMode').textContent = 'وضع عدم الاتصال';
        }
        
        // تخزين البيانات محلياً للعمل بدون إنترنت
        const appData = {
            medicines: [
                { name: "أموكسيسيلين بيطري", use: "مضاد حيوي لعلاج الالتهابات البكتيرية", dosage: "1 ملل لكل 10 كجم من وزن الحيوان مرة يومياً", price: "5,000 جنيه سوداني" },
                { name: "ايفرمكتين", use: "علاج الطفيليات الداخلية والخارجية", dosage: "1 ملل لكل 50 كجم من وزن الحيوان", price: "7,500 جنيه سوداني" },
                { name: "فيتامين أ د3 هـ", use: "مكمل غذائي لتقوية المناعة وتحسين الخصوبة", dosage: "1 ملل لكل 25 كجم من وزن الحيوان أسبوعياً", price: "4,000 جنيه سوداني" }
            ],
            companies: [
                { name: "شركة الدواجن السودانية", specialty: "أدوية ومستلزمات الدواجن", address: "الخرطوم، شارع الصناعة", phone: "0912345678" },
                { name: "شركة ريف للادوية البيطرية", specialty: "أدوية الماشية والأغنام", address: "الخرطوم بحري، منطقة الصناعات", phone: "0918765432" },
                { name: "مختبرات الأسماك السودانية", specialty: "أدوية وعلف الأسماك", address: "ولاية نهر النيل", phone: "0911223344" }
            ]
        };
        
        // حفظ البيانات في التخزين المحلي
        localStorage.setItem('veternaData', JSON.stringify(appData));
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>لوغو بيطرينا</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            min-height: 100vh;
            background: linear-gradient(to bottom, #f7f9fc, #e8f5e9);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 20px;
            text-align: center;
        }
        
        .logo-container {
            margin: 20px 0;
            padding: 20px;
            background: white;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            display: inline-block;
        }
        
        .logo {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        
        .logo-symbol {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(135deg, #2e7d32, #4caf50);
            position: relative;
            margin-bottom: 15px;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 5px 15px rgba(46, 125, 50, 0.3);
        }
        
        .animal-silhouette {
            position: absolute;
            width: 70%;
            height: 70%;
            background: white;
            -webkit-mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Cpath d='M30,30 Q50,10 70,30 Q90,50 70,70 Q50,90 30,70 Q10,50 30,30 Z' fill='white'/%3E%3Cpath d='M40,40 L35,25 M60,40 L65,25 M40,45 Q50,55 60,45' stroke='white' stroke-width='3' fill='none'/%3E%3C/svg%3E");
            mask-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Cpath d='M30,30 Q50,10 70,30 Q90,50 70,70 Q50,90 30,70 Q10,50 30,30 Z' fill='white'/%3E%3Cpath d='M40,40 L35,25 M60,40 L65,25 M40,45 Q50,55 60,45' stroke='white' stroke-width='3' fill='none'/%3E%3C/svg%3E");
            -webkit-mask-repeat: no-repeat;
            mask-repeat: no-repeat;
            -webkit-mask-position: center;
            mask-position: center;
        }
        
        .medical-cross {
            position: absolute;
            width: 40%;
            height: 40%;
            background: #ff8f00;
            clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
        }
        
        .logo-text {
            font-size: 28px;
            font-weight: bold;
            color: #2e7d32;
            margin-top: 10px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
        }
        
        .logo-subtext {
            font-size: 16px;
            color: #7cb342;
            margin-top: 5px;
        }
        
        .variations {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            margin-top: 40px;
        }
        
        .variation {
            background: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.08);
            width: 200px;
        }
        
        .variation .logo-symbol {
            width: 80px;
            height: 80px;
            margin: 0 auto 10px;
        }
        
        .variation .logo-text {
            font-size: 18px;
        }
        
        .color-1 { background: linear-gradient(135deg, #2e7d32, #4caf50); }
        .color-2 { background: linear-gradient(135deg, #1565c0, #42a5f5); }
        .color-3 { background: linear-gradient(135deg, #6a1b9a, #9c27b0); }
        .color-4 { background: linear-gradient(135deg, #c62828, #ef5350); }
        
        .explanation {
            max-width: 800px;
            margin: 40px auto;
            padding: 20px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.08);
            text-align: right;
            line-height: 1.6;
        }
        
        h1 {
            color: #2e7d32;
            margin-bottom: 30px;
        }
        
        h2 {
            color: #2e7d32;
            margin: 25px 0 15px;
        }
        
        p {
            margin-bottom: 15px;
            color: #444;
        }
    </style>
</head>
<body>
    <h1>تصميم لوغو لتطبيق "بيطرينا"</h1>
    
    <div class="logo-container">
        <div class="logo">
            <div class="logo-symbol">
                <div class="animal-silhouette"></div>
                <div class="medical-cross"></div>
            </div>
            <div class="logo-text">بيطرينا</div>
            <div class="logo-subtext">الخدمات البيطرية في السودان</div>
        </div>
    </div>
    
    <div class="explanation">
        <h2>رمزية اللوغو:</h2>
        <p>• <strong>الدائرة الخضراء:</strong> ترمز إلى الطبيعة والزراعة والحيوية</p>
        <p>• <strong>رمز الحيوان:</strong> يرمز إلى الماشية والحيوانات التي يهتم بها التطبيق</p>
        <p>• <strong>الصليب الطبي البرتقالي:</strong> يرمز إلى الرعاية الصحية والخدمات البيطرية</p>
        <p>• <strong>الألوان:</strong> الأخضر يرمز إلى الزراعة والطبيعة، البرتقالي يرمز إلى العناية والاهتمام</p>
        <p>• <strong>التصميم البسيط:</strong> يساعد في سهولة التعرف على اللوغو حتى في ظروف ضعف الإنترنت أو أحجام الشاشات الصغيرة</p>
    </div>
    
    <h2>تغيرات أخرى مقترحة للوغو:</h2>
    <div class="variations">
        <div class="variation">
            <div class="logo-symbol">
                <div class="animal-silhouette" style="background: #2e7d32;"></div>
                <div class="medical-cross" style="background: white;"></div>
            </div>
            <div class="logo-text">بيطرينا</div>
        </div>
        
        <div class="variation">
            <div class="logo-symbol color-2">
                <div class="animal-silhouette" style="background: white;"></div>
                <div class="medical-cross" style="background: #ff8f00;"></div>
            </div>
            <div class="logo-text" style="color: #1565c0;">بيطرينا</div>
        </div>
        
        <div class="variation">
            <div class="logo-symbol color-3">
                <div class="animal-silhouette" style="background: white;"></div>
                <div class="medical-cross" style="background: #ff8f00;"></div>
            </div>
            <div class="logo-text" style="color: #6a1b9a;">بيطرينا</div>
        </div>
        
        <div class="variation">
            <div class="logo-symbol color-4">
                <div class="animal-silhouette" style="background: white;"></div>
                <div class="medical-cross" style="background: #ffeb3b;"></div>
            </div>
            <div class="logo-text" style="color: #c62828;">بيطرينا</div>
        </div>
    </div>

    <script>
        // يمكن إضافة أي تفاعل هنا إذا لزم الأمر
    </script>
</body>
</html>
