<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصتي التعليمية - Dashboard Pro</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Cairo', sans-serif; background-color: #F8FBFF; overflow-x: hidden; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .slide-1 { background: linear-gradient(90deg, #0369A1, #0D9488); }
        .slide-2 { background: linear-gradient(90deg, #6366F1, #A855F7); }
        .slide-3 { background: linear-gradient(90deg, #F59E0B, #EF4444); }
        
        .style-math { background: linear-gradient(135deg, #0EA5E9, #7DD3FC); }
        .style-chem { background: linear-gradient(135deg, #7C3AED, #C084FC); }
        .style-phy { background: linear-gradient(135deg, #F59E0B, #FCD34D); }
        .style-bio { background: linear-gradient(135deg, #10B981, #6EE7B7); }
        .style-arabic { background: linear-gradient(135deg, #EC4899, #FBCFE8); } /* ثيم وردي مودرن للغة العربية */
        .style-english { background: linear-gradient(135deg, #1E3A8A, #3B82F6); } /* ثيم نيلي للغة الإنجليزية */
        
        .admin-card { background: white; border: 1px solid #f1f5f9; border-radius: 2rem; padding: 1.5rem; box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.05); }
        input, select { background: #f8fafc; border: 1px solid #e2e8f0; padding: 0.75rem 1rem; border-radius: 1rem; font-size: 0.875rem; outline: none; transition: all 0.3s; }
        input:focus { border-color: #0ea5e9; background: white; }
        
        .hidden { display: none; }
        .modal-active { display: flex; animation: slideUp 0.4s ease; }
        @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
        
        /* تأثيرات حركة السلايد بار الجانبي */
        .sidebar-transition { transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1); }

        /* تنسيقات الطباعة المخصصة لبطاقة الطالب الاستوديو */
        @media print {
            body * { visibility: hidden; background: transparent !important; }
            #print-card-area, #print-card-area * { visibility: visible; }
            #print-card-area { position: absolute; left: 0; top: 0; width: 100%; max-width: 100%; right: 0; }
        }
    </style>
</head>
<body class="max-w-md mx-auto min-h-screen bg-slate-50 shadow-2xl relative pb-24">

    <!-- حاوية مخفية لغرض توليد وطباعة البطاقة الذكية بجودة عالية -->
    <div id="print-card-area" class="hidden print:block p-6"></div>

    <!-- السلايد بار الجانبي -->
    <div id="sidebar-overlay" onclick="toggleSidebar()" class="fixed inset-0 bg-slate-900/40 backdrop-blur-xs z-[300] hidden max-w-md mx-auto"></div>
    <div id="app-sidebar" class="fixed top-0 right-0 bottom-0 w-72 bg-white z-[301] shadow-2xl p-6 flex flex-col justify-between sidebar-transition translate-x-full rounded-l-[2.5rem]">
        <div class="space-y-6 overflow-y-auto no-scrollbar flex-1">
            <!-- رأس السلايد بار -->
            <div class="flex justify-between items-center pb-4 border-b border-slate-100">
                <div class="flex items-center gap-2">
                    <div class="w-8 h-8 rounded-xl bg-sky-600 flex items-center justify-center text-white text-xs font-black">ME</div>
                    <h3 class="font-black text-sm text-slate-800">منصتي التعليمية</h3>
                </div>
                <button onclick="toggleSidebar()" class="w-8 h-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-500 text-xs font-bold">✕</button>
            </div>

            <!-- معلومات الطالب الحالي -->
            <div class="bg-slate-50 p-4 rounded-2xl border border-slate-100 space-y-2">
                <p class="text-[10px] font-bold text-sky-600 uppercase tracking-wider">👤 بيانات الطالب الحالي</p>
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full bg-sky-200 flex items-center justify-center text-sm font-bold text-sky-700">ك</div>
                    <div>
                        <h4 id="sb-student-name" class="text-xs font-black text-slate-800">كرار حيدر</h4>
                        <p class="text-[9px] text-slate-400">حالة الحساب: <span class="text-green-500 font-bold">نشط</span></p>
                    </div>
                </div>
            </div>

            <!-- تفاصيل الحقول والمعلومات الأساسية للمنصة -->
            <div class="space-y-3">
                <p class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">ℹ️ معلومات المنصة والحقول</p>
                <div class="grid grid-cols-2 gap-2">
                    <div class="p-3 bg-sky-50 rounded-xl text-center border border-sky-100/50">
                        <p class="text-xs font-black text-sky-700" id="sb-count-math">0</p>
                        <p class="text-[8px] text-slate-500 font-bold">مدرسين رياضيات</p>
                    </div>
                    <div class="p-3 bg-purple-50 rounded-xl text-center border border-purple-100/50">
                        <p class="text-xs font-black text-purple-700" id="sb-count-chem">0</p>
                        <p class="text-[8px] text-slate-500 font-bold">مدرسين كيمياء</p>
                    </div>
                    <div class="p-3 bg-amber-50 rounded-xl text-center border border-amber-100/50">
                        <p class="text-xs font-black text-amber-700" id="sb-count-phy">0</p>
                        <p class="text-[8px] text-slate-500 font-bold">مدرسين فيزياء</p>
                    </div>
                    <div class="p-3 bg-emerald-50 rounded-xl text-center border border-emerald-100/50">
                        <p class="text-xs font-black text-emerald-700" id="sb-count-bio">0</p>
                        <p class="text-[8px] text-slate-500 font-bold">مدرسين أحياء</p>
                    </div>
                    <div class="p-3 bg-pink-50 rounded-xl text-center border border-pink-100/50">
                        <p class="text-xs font-black text-pink-700" id="sb-count-arabic">0</p>
                        <p class="text-[8px] text-slate-500 font-bold">مدرسين لغة عربية</p>
                    </div>
                    <div class="p-3 bg-blue-50 rounded-xl text-center border border-blue-100/50">
                        <p class="text-xs font-black text-blue-900" id="sb-count-english">0</p>
                        <p class="text-[8px] text-slate-500 font-bold">مدرسين لغة إنجليزية</p>
                    </div>
                </div>
            </div>

            <!-- الإعدادات العامة للمنصة -->
            <div class="space-y-3 pt-2">
                <p class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">⚙️ الإعدادات والنظام</p>
                <div class="space-y-1">
                    <div class="flex items-center justify-between p-3 hover:bg-slate-50 rounded-xl cursor-pointer transition-all">
                        <span class="text-xs font-bold text-slate-700">🌙 الوضع الليلي</span>
                        <span class="text-[10px] text-slate-400 font-bold">قريباً</span>
                    </div>
                    <div class="flex items-center justify-between p-3 hover:bg-slate-50 rounded-xl cursor-pointer transition-all">
                        <span class="text-xs font-bold text-slate-700">🔔 التنبيهات الفورية</span>
                        <span class="text-green-500 text-[10px] font-bold">مفعلة</span>
                    </div>
                    <div onclick="localStorage.clear(); location.reload();" class="flex items-center justify-between p-3 hover:bg-rose-50 rounded-xl cursor-pointer transition-all text-rose-600">
                        <span class="text-xs font-black">🧹 مسح التخزين المؤقت</span>
                        <span class="text-[10px]">🔄</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- أسفل السلايد بار -->
        <div class="pt-4 border-t border-slate-100 text-center">
            <p class="text-[9px] font-bold text-slate-400">إصدار المنصة الذكية v4.2 Pro</p>
        </div>
    </div>

    <!-- واجهة بروفايل المدرس -->
    <div id="teacher-profile-view" class="fixed inset-0 bg-white z-[200] hidden overflow-y-auto no-scrollbar">
        <div class="relative h-48 bg-slate-900">
            <button onclick="closeTeacherProfile()" class="absolute top-4 right-4 z-20 w-10 h-10 bg-black/20 backdrop-blur-md rounded-full text-white">✕</button>
            <div class="absolute bottom-[-20px] right-6 flex items-end gap-4">
                <img id="tp-avatar" src="" class="w-24 h-24 rounded-[2rem] border-4 border-white shadow-xl object-cover bg-white">
                <div class="mb-6">
                    <h2 id="tp-name" class="text-xl font-black text-white drop-shadow-md"></h2>
                    <span id="tp-sub" class="bg-sky-500 text-white text-[10px] px-3 py-1 rounded-full font-bold"></span>
                </div>
            </div>
        </div>
        <div class="p-6 pt-12 space-y-6">
            <div id="content-chapters" class="space-y-6"></div>
        </div>
    </div>

    <!-- واجهة الصفحة الرئيسية -->
    <section id="home-view" class="p-4 space-y-6">
        <header class="flex justify-between items-center py-2">
            <div class="flex items-center gap-3 text-slate-800">
                <button onclick="toggleSidebar()" class="w-12 h-12 rounded-2xl bg-sky-600 flex items-center justify-center text-white text-xl font-black shadow-lg shadow-sky-200 cursor-pointer active:scale-95 transition-all">☰</button>
                <div><p class="text-[10px] text-sky-600 font-bold">منصتي التعليمية</p><h2 class="text-sm font-black italic">Minasati Edu</h2></div>
            </div>
            <div class="w-10 h-10 rounded-xl bg-white border border-slate-100 flex items-center justify-center shadow-sm relative">
                🔔
                <span id="notif-badge" class="absolute top-1 right-1 w-2.5 h-2.5 bg-rose-500 rounded-full hidden"></span>
            </div>
        </header>

        <div id="main-slider" class="w-full h-40 rounded-[2.5rem] p-6 text-white relative overflow-hidden shadow-xl transition-all duration-700 slide-1">
            <h4 id="slide-main-title" class="text-xl font-black mb-1">لوحة تحكم ذكية</h4>
            <p class="text-[10px] opacity-80 font-bold">إدارة المدرسين والطلاب في مكان واحد</p>
            <div id="slider-dots" class="absolute left-6 bottom-6 flex gap-1"></div>
        </div>

        <!-- حاوية المواد بالشاشة الرئيسية (سيتم تعبئتها بـ 6 مواد تلقائياً) -->
        <div id="subjects-container" class="grid grid-cols-2 gap-4"></div>
    </section>

    <!-- واجهة عرض الدورات -->
    <section id="courses-view" class="hidden p-5 space-y-6 pb-32">
        <div class="flex justify-between items-center">
            <h2 class="text-2xl font-black text-slate-800 tracking-tighter">🎓 دوراتي التعليمية</h2>
            <span class="bg-sky-100 text-sky-600 text-[10px] px-3 py-1 rounded-full font-black">جدول المحاضرات</span>
        </div>
        <div id="courses-list-container" class="space-y-4"></div>
    </section>

    <!-- واجهة الإدارة -->
    <section id="admin-view" class="hidden p-5 space-y-6 pb-32">
        <div class="flex justify-between items-center">
            <h2 class="text-2xl font-black text-slate-800 tracking-tighter">⚙️ الإدارة المركزية</h2>
            <span class="bg-green-100 text-green-600 text-[10px] px-3 py-1 rounded-full font-black">Admin Mode</span>
        </div>

        <div class="grid grid-cols-3 gap-3">
            <div class="bg-white p-3 rounded-2xl border border-slate-100 text-center shadow-sm">
                <p id="stat-teachers" class="text-lg font-black text-sky-600">0</p>
                <p class="text-[8px] font-bold text-slate-400 uppercase">مدرس</p>
            </div>
            <div class="bg-white p-3 rounded-2xl border border-slate-100 text-center shadow-sm">
                <p id="stat-students" class="text-lg font-black text-indigo-600">0</p>
                <p class="text-[8px] font-bold text-slate-400 uppercase">طالب</p>
            </div>
            <div class="bg-white p-3 rounded-2xl border border-slate-100 text-center shadow-sm">
                <p id="stat-courses" class="text-lg font-black text-rose-600">0</p>
                <p class="text-[8px] font-bold text-slate-400 uppercase">دورة</p>
            </div>
        </div>

        <div class="flex gap-2 overflow-x-auto no-scrollbar pb-2">
            <button onclick="switchAdminTab('t-manage')" class="adm-tab active-tab bg-sky-600 text-white px-5 py-2 rounded-xl text-xs font-bold shrink-0 shadow-md transition-all">إدارة المدرسين</button>
            <button onclick="switchAdminTab('c-manage')" class="adm-tab bg-white text-slate-400 px-5 py-2 rounded-xl text-xs font-bold shrink-0 border border-slate-100 transition-all">إدارة المحتوى</button>
            <button onclick="switchAdminTab('s-manage')" class="adm-tab bg-white text-slate-400 px-5 py-2 rounded-xl text-xs font-bold shrink-0 border border-slate-100 transition-all">إدارة الطلاب</button>
        </div>

        <!-- إدارة المدرسين -->
        <div id="adm-t-manage" class="admin-section space-y-4">
            <div class="admin-card space-y-3">
                <h4 class="font-black text-sm text-slate-700">➕ إضافة مدرس جديد</h4>
                <div class="flex flex-col gap-2">
                    <select id="adm-t-sub" class="w-full"></select>
                    <input type="text" id="adm-t-name" placeholder="اسم المدرس الثلاثي">
                    <label class="bg-slate-100 p-3 rounded-xl border-2 border-dashed border-slate-300 text-center cursor-pointer">
                        <span id="img-status" class="text-[10px] font-bold text-slate-500">اختر صورة المدرس</span>
                        <input type="file" id="adm-t-file" accept="image/*" class="hidden">
                    </label>
                    <button onclick="actionSaveTeacher()" class="bg-sky-600 text-white py-3 rounded-xl font-black text-sm shadow-lg">تأكيد الإضافة</button>
                </div>
            </div>
        </div>

        <!-- إدارة المحتوى -->
        <div id="adm-c-manage" class="admin-section hidden space-y-4">
            <div class="admin-card space-y-3 border-indigo-100">
                <h4 class="font-black text-sm text-indigo-700">📚 إدارة فصول ومحاضرات المدرس</h4>
                
                <select id="adm-c-select-t" class="w-full"></select>
                
                <select id="adm-c-grade" class="w-full">
                    <option value="الأول متوسط">الأول متوسط</option>
                    <option value="الثاني متوسط">الثاني متوسط</option>
                    <option value="الثالث متوسط">الثالث متوسط</option>
                    <option value="الرابع إعدادي">الرابع إعدادي</option>
                    <option value="الخامس إعدادي">الخامس إعدادي</option>
                    <option value="السادس إعدادي">السادس إعدادي</option>
                </select>

                <select id="adm-c-title" class="w-full">
                    <option value="الفصل الأول">الفصل الأول</option>
                    <option value="الفصل الثاني">الفصل الثاني</option>
                    <option value="الفصل الثالث">الفصل الثالث</option>
                    <option value="الفصل الرابع">الفصل الرابع</option>
                    <option value="الفصل الخامس">الفصل الخامس</option>
                    <option value="الفصل السادس">الفصل السادس</option>
                    <option value="الفصل السابع">الفصل السابع</option>
                    <option value="الفصل الثامن">الفصل الثامن</option>
                    <option value="الفصل التاسع">الفصل التاسع</option>
                    <option value="الفصل العاشر">الفصل العاشر</option>
                </select>

                <select id="adm-c-lecture-num" class="w-full">
                    <option value="المحاضرة 1">المحاضرة 1</option>
                    <option value="المحاضرة 2">المحاضرة 2</option>
                    <option value="المحاضرة 3">المحاضرة 3</option>
                    <option value="المحاضرة 4">المحاضرة 4</option>
                    <option value="المحاضرة 5">المحاضرة 5</option>
                    <option value="المحاضرة 6">المحاضرة 6</option>
                    <option value="المحاضرة 7">المحاضرة 7</option>
                    <option value="المحاضرة 8">المحاضرة 8</option>
                    <option value="المحاضرة 9">المحاضرة 9</option>
                    <option value="المحاضرة 10">المحاضرة 10</option>
                </select>

                <input type="text" id="adm-c-video" placeholder="رابط فيديو المحاضرة (YouTube)">
                
                <label class="bg-slate-100 p-3 rounded-xl border-2 border-dashed border-indigo-200 text-center cursor-pointer flex flex-col items-center justify-center gap-1">
                    <span id="pdf-status" class="text-[11px] font-black text-indigo-600">📁 اضغط لاختيار ملف الملزمة (PDF)</span>
                    <input type="file" id="adm-c-pdf" accept=".pdf" class="hidden">
                </label>
                
                <button onclick="actionAddChapter()" class="w-full bg-indigo-600 text-white py-3 rounded-xl font-black text-sm shadow-lg">حفظ ونشر المحاضرة</button>
            </div>

            <!-- إضافة دورة جديدة -->
            <div class="admin-card space-y-3 border-amber-100 mt-4">
                <h4 class="font-black text-sm text-amber-600">📅 إضافة دورة جديدة (كورس)</h4>
                <input type="text" id="adm-co-title" placeholder="اسم الدورة">
                <select id="adm-co-teacher" class="w-full"></select>
                
                <!-- وقت المحاضرة -->
                <div class="flex flex-col gap-1">
                    <label class="text-[11px] font-bold text-slate-500 mr-1">⏰ وقت بدء المحاضرة:</label>
                    <input type="time" id="adm-co-time" class="w-full">
                </div>

                <!-- مدة المحاضرة بالساعات -->
                <input type="number" id="adm-co-duration" placeholder="مدة المحاضرة (بالساعات - مثال: 2)" min="1">

                <!-- اختيار أيام الأسبوع المتعددة -->
                <div class="bg-slate-50 p-3 rounded-xl border border-slate-100 space-y-2">
                    <label class="text-[11px] font-bold text-slate-500 block">📅 الأيام المحددة للدورة:</label>
                    <div class="grid grid-cols-3 gap-2 text-[11px] font-bold text-slate-700">
                        <label class="flex items-center gap-1"><input type="checkbox" name="co-days" value="السبت"> السبت</label>
                        <label class="flex items-center gap-1"><input type="checkbox" name="co-days" value="الأحد"> الأحد</label>
                        <label class="flex items-center gap-1"><input type="checkbox" name="co-days" value="الإثنين"> الإثنين</label>
                        <label class="flex items-center gap-1"><input type="checkbox" name="co-days" value="الثلاثاء"> الثلاثاء</label>
                        <label class="flex items-center gap-1"><input type="checkbox" name="co-days" value="الأربعاء"> الأربعاء</label>
                        <label class="flex items-center gap-1"><input type="checkbox" name="co-days" value="الخميس"> الخميس</label>
                    </div>
                </div>

                <!-- نظام التنبيه قبل بيوم للمدرس والطالب -->
                <div class="flex items-center justify-between p-3 bg-amber-50/50 border border-amber-100 rounded-xl">
                    <div class="flex flex-col">
                        <span class="text-xs font-black text-amber-800">🔔 تفعيل التنبيه الذكي قبل بـ 24 ساعة</span>
                        <span class="text-[9px] text-slate-400 font-bold">إرسال إشعار تلقائي للمدرس والطالب قبل المحاضرة بيوم</span>
                    </div>
                    <label class="relative inline-flex items-center cursor-pointer">
                        <input type="checkbox" id="adm-co-alert" class="sr-only peer" checked>
                        <div class="w-9 h-5 bg-slate-200 peer-focus:outline-none rounded-full peer peer-checked:after:translate-x-full rtl:peer-checked:after:-translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:start-[2px] after:bg-white after:border-slate-300 after:border after:rounded-full after:h-4 after:w-4 after:transition-all peer-checked:bg-amber-500"></div>
                    </label>
                </div>

                <input type="number" id="adm-co-count" placeholder="عدد الطلاب المسجلين">
                <button onclick="actionAddCourse()" class="w-full bg-amber-500 text-white py-3 rounded-xl font-black text-sm shadow-lg">حفظ الدورة</button>
            </div>
        </div>

        <!-- إدارة الطلاب -->
        <div id="adm-s-manage" class="admin-section hidden space-y-4">
            <!-- نموذج تسجيل الطلاب الجديد -->
            <div class="admin-card space-y-3 border-sky-100">
                <h4 class="font-black text-sm text-sky-700">👤 تسجيل طالب جديد وتوليد كود الدخول</h4>
                <div class="flex flex-col gap-2">
                    <input type="text" id="adm-s-name" placeholder="اسم الطالب الثلاثي">
                    <input type="tel" id="adm-s-phone" placeholder="رقم هاتف الطالب">
                    <input type="text" id="adm-s-parent" placeholder="اسم ولي الأمر">
                    <input type="tel" id="adm-s-parent-phone" placeholder="رقم هاتف ولي الأمر">
                    
                    <select id="adm-s-grade" class="w-full">
                        <option value="الأول متوسط">الأول متوسط</option>
                        <option value="الثاني متوسط">الثاني متوسط</option>
                        <option value="الثالث متوسط">الثالث متوسط</option>
                        <option value="الرابع إعدادي">الرابع إعدادي</option>
                        <option value="الخامس إعدادي">الخامس إعدادي</option>
                        <option value="السادس إعدادي">السادس إعدادي</option>
                    </select>

                    <select id="adm-s-type" class="w-full" onchange="toggleCourseSelection()">
                        <option value="إلكتروني">إلكتروني عام</option>
                        <option value="دورات">دورات خاصة</option>
                    </select>

                    <select id="adm-s-course" class="w-full">
                        <!-- يتم ملؤها ديناميكياً بالدورات المتاحة -->
                    </select>

                    <button onclick="actionRegisterStudent()" class="bg-sky-600 text-white py-3 rounded-xl font-black text-sm shadow-lg mt-1">
                        ✨ تسجيل الطالب وتوليد كود الدخول
                    </button>
                </div>
            </div>

            <div class="admin-card border-rose-100 bg-rose-50/20">
                <h4 class="font-black text-sm text-rose-600 mb-2">🔔 تبليغات الحضور الحالية</h4>
                <div id="admin-attendance-logs" class="space-y-2 max-h-48 overflow-y-auto no-scrollbar text-[11px]">
                    <p class="text-slate-400 italic text-center py-2">لا توجد تبليغات حضور بعد</p>
                </div>
            </div>

            <div class="admin-card">
                <h4 class="font-black text-sm text-slate-700 mb-2">👥 قائمة الطلاب المسجلين</h4>
                
                <!-- حقل البحث الجديد المتناسق مع التصميم -->
                <div class="mb-4 relative">
                    <input type="text" id="student-search-input" oninput="refreshStudentsList()" placeholder="🔍 ابحث عن الطالب بالاسم هنا..." class="w-full bg-slate-50 border border-slate-200 rounded-xl py-2 px-4 text-xs font-bold outline-none focus:border-sky-500">
                </div>

                <div id="students-list" class="space-y-3">
                    <!-- يتم تحميل الطلاب برمجياً هنا -->
                </div>
            </div>
        </div>
    </section>

    <!-- شريط التنقل السفلي -->
    <nav class="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-white/90 backdrop-blur-md border-t border-slate-100 p-4 flex justify-around rounded-t-[2.5rem] shadow-2xl z-50">
        <button onclick="showSection('home')" id="nav-home" class="flex flex-col items-center gap-1 text-sky-600 transition-all"><span class="text-2xl">🏠</span><span class="text-[10px] font-black tracking-tight">الرئيسية</span></button>
        <button onclick="showSection('courses')" id="nav-courses" class="flex flex-col items-center gap-1 text-slate-300 transition-all"><span class="text-2xl opacity-50">🎓</span><span class="text-[10px] font-bold">الدورات</span></button>
        <button onclick="showSection('admin')" id="nav-admin" class="flex flex-col items-center gap-1 text-slate-300 transition-all"><span class="text-2xl opacity-50">⚙️</span><span class="text-[10px] font-bold">الإدارة</span></button>
    </nav>

    <!-- مودال اختيار المدرسين -->
    <div id="sub-modal" class="fixed inset-0 bg-slate-900/60 z-[100] hidden items-end justify-center backdrop-blur-sm">
        <div class="bg-white w-full rounded-t-[3rem] p-8 space-y-6 max-h-[80vh] overflow-y-auto">
            <h3 id="modal-title" class="text-2xl font-black text-slate-800 tracking-tighter"></h3>
            <div id="modal-body" class="grid grid-cols-1 gap-4"></div>
            <button onclick="closeModal()" class="w-full bg-slate-100 text-slate-500 py-3 rounded-2xl font-bold text-sm mt-4">إغلاق القائمة</button>
        </div>
    </div>

    <script>
        // 1. قاعدة البيانات المحلية المتكاملة
        let db = JSON.parse(localStorage.getItem('MN_EDU_DB')) || {
            subjects: ["الرياضيات", "الكيمياء", "الفيزياء", "الاحياء", "اللغة العربية", "اللغة الانجليزية"],
            teachers: [],
            students: [],
            courses: [],
            attendanceLogs: []
        };

        // التحقق لضمان إدخال المواد الجديدة في التخزين في حال كان فارغاً عند العميل
        if (!db.subjects.includes("اللغة العربية")) db.subjects.push("اللغة العربية");
        if (!db.subjects.includes("اللغة الانجليزية")) db.subjects.push("اللغة الانجليزية");

        // ثيمات الخلفيات والأيقونات لكل مادة
        const subStyles = {
            'الرياضيات': {icon:'📐', class:'style-math'},
            'الكيمياء': {icon:'🧪', class:'style-chem'},
            'الفيزياء': {icon:'⚡', class:'style-phy'},
            'الاحياء': {icon:'🧬', class:'style-bio'},
            'اللغة العربية': {icon:'📝', class:'style-arabic'},
            'اللغة الانجليزية': {icon:'🔤', class:'style-english'}
        };

        function toggleSidebar() {
            const sidebar = document.getElementById('app-sidebar');
            const overlay = document.getElementById('sidebar-overlay');
            
            if (sidebar.classList.contains('translate-x-full')) {
                overlay.classList.remove('hidden');
                sidebar.classList.remove('translate-x-full');
            } else {
                sidebar.classList.add('translate-x-full');
                overlay.classList.add('hidden');
            }
        }

        // تحويل حالة تفعيل حقل اختيار الدورة بناءً على نوع الدراسة اختيار (دورات)
        function toggleCourseSelection() {
            const type = document.getElementById('adm-s-type').value;
            const courseSelect = document.getElementById('adm-s-course');
            if (type === 'إلكتروني') {
                if(courseSelect) {
                    courseSelect.disabled = true;
                    courseSelect.innerHTML = `<option value="كل الدورات الإلكترونية">كل الدورات الإلكترونية</option>`;
                }
            } else {
                if(courseSelect) {
                    courseSelect.disabled = false;
                    populateStudentCourseDropdown();
                }
            }
        }

        function populateStudentCourseDropdown() {
            const courseSelect = document.getElementById('adm-s-course');
            if (!courseSelect) return;
            if(db.courses && db.courses.length > 0) {
                courseSelect.innerHTML = db.courses.map(c => `<option value="${c.title}">${c.title} (${c.teacher})</option>`).join('');
            } else {
                courseSelect.innerHTML = `<option value="لا توجد دورات مضافة">لا توجد دورات مضافة</option>`;
            }
        }

        // بناء وعرض الواجهات والمواد ديناميكياً
        function refreshUI() {
            const container = document.getElementById('subjects-container');
            container.innerHTML = db.subjects.map(s => {
                const st = subStyles[s] || {icon:'📓', class:'bg-slate-400'};
                const count = db.teachers.filter(t => t.sub === s).length;
                return `
                <div onclick="openSubModal('${s}')" class="${st.class} p-5 h-36 rounded-[2.2rem] flex flex-col justify-between shadow-lg relative overflow-hidden active:scale-95 transition-all text-white">
                    <span class="absolute -top-3 -left-3 text-5xl opacity-20 rotate-12">${st.icon}</span>
                    <div class="w-10 h-10 bg-white/20 backdrop-blur-md rounded-xl flex items-center justify-center text-xl z-10">${st.icon}</div>
                    <div class="z-10"><h4 class="font-black text-xs">${s}</h4><p class="text-[8px] font-bold opacity-70">${count} مدرسين</p></div>
                </div>`;
            }).join('');

            document.getElementById('stat-teachers').innerText = db.teachers.length;
            document.getElementById('stat-courses').innerText = db.courses ? db.courses.length : 0;
            document.getElementById('stat-students').innerText = db.students ? db.students.length : 0;
            
            // تحديث الإحصائيات داخل السلايد بار الجانبي
            document.getElementById('sb-count-math').innerText = db.teachers.filter(t => t.sub === 'الرياضيات').length;
            document.getElementById('sb-count-chem').innerText = db.teachers.filter(t => t.sub === 'الكيمياء').length;
            document.getElementById('sb-count-phy').innerText = db.teachers.filter(t => t.sub === 'الفيزياء').length;
            document.getElementById('sb-count-bio').innerText = db.teachers.filter(t => t.sub === 'الاحياء').length;
            document.getElementById('sb-count-arabic').innerText = db.teachers.filter(t => t.sub === 'اللغة العربية').length;
            document.getElementById('sb-count-english').innerText = db.teachers.filter(t => t.sub === 'اللغة الانجليزية').length;

            document.getElementById('adm-t-sub').innerHTML = db.subjects.map(s => `<option value="${s}">${s}</option>`).join('');
            document.getElementById('adm-c-select-t').innerHTML = db.teachers.map(t => `<option value="${t.id}">${t.name} - ${t.sub}</option>`).join('');
            
            const coTeacherSelect = document.getElementById('adm-co-teacher');
            if (coTeacherSelect) {
                coTeacherSelect.innerHTML = db.teachers.map(t => `<option value="${t.name}">${t.name} (${t.sub})</option>`).join('') || `<option value="">لا يوجد مدرسين بعد</option>`;
            }

            toggleCourseSelection();
            refreshCoursesList();
            refreshAttendanceLogs();
            refreshStudentsList();
            localStorage.setItem('MN_EDU_DB', JSON.stringify(db));
        }

        function switchAdminTab(target) {
            document.querySelectorAll('.admin-section').forEach(s => s.classList.add('hidden'));
            document.getElementById('adm-' + target).classList.remove('hidden');
            document.querySelectorAll('.adm-tab').forEach(b => {
                b.classList.remove('bg-sky-600', 'text-white', 'shadow-md');
                b.classList.add('bg-white', 'text-slate-400');
            });
            event.target.classList.add('bg-sky-600', 'text-white', 'shadow-md');
        }

        let tempImg = "";
        document.getElementById('adm-t-file').addEventListener('change', (e) => {
            const reader = new FileReader();
            reader.onload = () => { tempImg = reader.result; document.getElementById('img-status').innerText = "✅ تم تحميل الصورة"; };
            reader.readAsDataURL(e.target.files[0]);
        });

        let tempPdfData = "";
        document.getElementById('adm-c-pdf').addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;
            if (file.type !== "application/pdf") {
                alert("يرجير اختيار ملف بصيغة PDF فقط");
                e.target.value = "";
                return;
            }
            const reader = new FileReader();
            reader.onload = () => { 
                tempPdfData = reader.result; 
                document.getElementById('pdf-status').innerText = "✅ تم تحميل ملف الـ PDF بنجاح"; 
            };
            reader.readAsDataURL(file);
        });

        function actionSaveTeacher() {
            const name = document.getElementById('adm-t-name').value;
            const sub = document.getElementById('adm-t-sub').value;
            if(!name || !tempImg) return alert("يرجى ملء البيانات");
            db.teachers.push({ id: Date.now(), name, sub, img: tempImg, gradeData: {} });
            tempImg = ""; document.getElementById('adm-t-name').value = "";
            document.getElementById('img-status').innerText = "اختر صورة المدرس";
            refreshUI(); alert("تم حفظ المدرس بنجاح");
        }

        function actionAddChapter() {
            const tId = document.getElementById('adm-c-select-t').value;
            const grade = document.getElementById('adm-c-grade').value;
            const chapterTitle = document.getElementById('adm-c-title').value;
            const lectureNum = document.getElementById('adm-c-lecture-num').value;
            const video = document.getElementById('adm-c-video').value;
            
            if(!tId) return alert("يرجى اختيار المدرس أولاً");
            if(!video) return alert("يرجى إضافة رابط المحاضرة");

            const teacher = db.teachers.find(t => t.id == tId);
            if(teacher) {
                if (!teacher.gradeData) teacher.gradeData = {};
                if (!teacher.gradeData[grade]) teacher.gradeData[grade] = {};
                if (!teacher.gradeData[grade][chapterTitle]) {
                    teacher.gradeData[grade][chapterTitle] = { pdf: "", lectures: [] };
                }

                if(tempPdfData) {
                    teacher.gradeData[grade][chapterTitle].pdf = tempPdfData;
                }

                const currentLectures = teacher.gradeData[grade][chapterTitle].lectures;
                const existingLecIndex = currentLectures.findIndex(l => l.num === lectureNum);

                if (existingLecIndex > -1) {
                    currentLectures[existingLecIndex].video = video;
                } else {
                    currentLectures.push({ num: lectureNum, video: video });
                }

                currentLectures.sort((a, b) => parseInt(a.num.replace('المحاضرة ', '')) - parseInt(b.num.replace('المحاضرة ', '')));

                tempPdfData = ""; 
                document.getElementById('pdf-status').innerText = "📁 اضغط لاختيار ملف الملزمة (PDF)";
                document.getElementById('adm-c-pdf').value = "";
                document.getElementById('adm-c-video').value = "";

                refreshUI(); 
                alert(`تم بنجاح نشر ${lectureNum} في ${chapterTitle} لـ (${grade})`);
            }
        }

        function actionAddCourse() {
            const title = document.getElementById('adm-co-title').value;
            const teacher = document.getElementById('adm-co-teacher').value;
            const time = document.getElementById('adm-co-time').value;
            const duration = document.getElementById('adm-co-duration').value;
            const count = document.getElementById('adm-co-count').value || 0;
            const isAlertActive = document.getElementById('adm-co-alert').checked;

            const selectedDays = [];
            document.querySelectorAll('input[name="co-days"]:checked').forEach(cb => {
                selectedDays.push(cb.value);
            });

            if(!title || !teacher || !time || !duration || selectedDays.length === 0) {
                return alert("يرجى ملء كافة تفاصيل الدورة واختيار أيام المحاضرات");
            }

            const timeSplit = time.split(':');
            let hours = parseInt(timeSplit[0]);
            const minutes = timeSplit[1];
            const ampm = hours >= 12 ? 'مساءً' : 'صباحاً';
            hours = hours % 12;
            hours = hours ? hours : 12; 
            const formattedTime = `${hours}:${minutes} ${ampm}`;

            if(!db.courses) db.courses = [];
            db.courses.push({ 
                id: Date.now(), 
                title, 
                teacher, 
                time: formattedTime, 
                duration: duration,
                days: selectedDays.join(' و '), 
                alertStatus: isAlertActive ? "مفعل 🔔" : "معطل 🔕",
                studentCount: count 
            });
            
            document.getElementById('adm-co-title').value = "";
            document.getElementById('adm-co-time').value = "";
            document.getElementById('adm-co-duration').value = "";
            document.getElementById('adm-co-count').value = "";
            document.querySelectorAll('input[name="co-days"]').forEach(cb => cb.checked = false);

            refreshUI(); 
            alert("تم حفظ وجدولة الدورة بنجاح ونظام التنبيهات يعمل!");
        }

        // دالة توليد كود الدخول العشوائي الذكي للطالب الجديد
        function generateStudentCode() {
            const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
            let code = "";
            for (let i = 0; i < 4; i++) {
                code += chars.charAt(Math.floor(Math.random() * chars.length));
            }
            return `EDU-${code}`;
        }

        function actionRegisterStudent() {
            const name = document.getElementById('adm-s-name').value;
            const phone = document.getElementById('adm-s-phone').value;
            const parent = document.getElementById('adm-s-parent').value;
            const parentPhone = document.getElementById('adm-s-parent-phone').value;
            const grade = document.getElementById('adm-s-grade').value;
            const type = document.getElementById('adm-s-type').value;
            const courseName = document.getElementById('adm-s-course').value;

            if(!name || !phone || !parent || !parentPhone) {
                return alert("يرجى ملء كافة معلومات الطالب وولي أمره لإتمام التسجيل");
            }

            const studentCode = generateStudentCode();
            const now = new Date();
            const formattedDate = `${now.getFullYear()}/${String(now.getMonth() + 1).padStart(2, '0')}/${String(now.getDate()).padStart(2, '0')}`;

            if(!db.students) db.students = [];
            db.students.unshift({
                id: Date.now(),
                name,
                phone,
                parent,
                parentPhone,
                grade,
                type,
                courseName,
                code: studentCode,
                date: formattedDate,
                status: "نشط"
            });

            // تفريغ الحقول
            document.getElementById('adm-s-name').value = "";
            document.getElementById('adm-s-phone').value = "";
            document.getElementById('adm-s-parent').value = "";
            document.getElementById('adm-s-parent-phone').value = "";

            refreshUI();
            alert(`🎉 تم تسجيل الطالب بنجاح!\n🔑 كود الدخول المولد له هو: ${studentCode}`);
        }

        // وظيفة طباعة وتوليد بطاقة الـ PDF الذكية للطالب الحالي
        function printStudentCard(id) {
            const s = db.students.find(student => student.id == id);
            if(!s) return;

            const printArea = document.getElementById('print-card-area');
            printArea.innerHTML = `
                <div style="direction: rtl; font-family: 'Cairo', sans-serif; max-width: 400px; margin: 20px auto; border: 3px solid #0ea5e9; padding: 25px; border-radius: 2rem; background: #ffffff; box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1); position: relative;">
                    <div style="text-align: center; margin-bottom: 20px; border-b: 2px dashed #e2e8f0; padding-bottom: 15px;">
                        <h2 style="font-size: 22px; font-weight: 900; color: #0ea5e9; margin: 0;">منصتي التعليمية الذكية</h2>
                        <p style="font-size: 11px; color: #64748b; font-weight: bold; margin: 5px 0 0 0;">بطاقة الدخول الرسمية للطالب</p>
                    </div>
                    <div style="margin-bottom: 20px; background: #f8fafc; padding: 15px; border-radius: 1.5rem; border: 1px solid #edf2f7;">
                        <p style="font-size: 14px; margin: 6px 0; color: #1e293b;">👤 <b>اسم الطالب:</b> ${s.name}</p>
                        <p style="font-size: 13px; margin: 6px 0; color: #1e293b;">🏫 <b>المرحلة الدراسية:</b> ${s.grade}</p>
                        <p style="font-size: 13px; margin: 6px 0; color: #1e293b;">🎯 <b>نوع النظام:</b> [${s.type}] - ${s.courseName}</p>
                        <p style="font-size: 13px; margin: 6px 0; color: #1e293b;">📅 <b>تاريخ التسجيل:</b> ${s.date}</p>
                    </div>
                    <div style="text-align: center; background: linear-gradient(135deg, #0ea5e9, #2563eb); padding: 15px; border-radius: 1.5rem; color: #ffffff; box-shadow: 0 4px 6px -1px rgba(14, 165, 233, 0.2);">
                        <p style="font-size: 11px; margin: 0 0 5px 0; font-weight: bold; opacity: 0.9;">🔑 كود الدخول الخاص بك (سري)</p>
                        <p style="font-size: 26px; font-weight: 900; margin: 0; letter-spacing: 2px;">${s.code}</p>
                    </div>
                    <div style="text-align: center; margin-top: 20px;">
                        <p style="font-size: 10px; color: #94a3b8; font-weight: bold; margin: 0;">يرجى الاحتفاظ بالبطاقة لاستخدامها عند تسجيل الدخول للمنصة</p>
                    </div>
                </div>
            `;

            window.print();
        }

        // وظيفة مشاركة بيانات بطاقة الطالب عبر الواتساب بنص منسق
        function shareStudentWhatsApp(id) {
            const s = db.students.find(student => student.id == id);
            if(!s) return;

            const message = `✨ *بطاقة دخول الطالب الرسمية* ✨%0A%0A` +
                            `👤 *اسم الطالب:* ${s.name}%0A` +
                            `🏫 *المرحلة الدراسية:* ${s.grade}%0A` +
                            `🎯 *نوع الاشتراك:* [${s.type}] ${s.courseName}%0A` +
                            `📅 *تاريخ التسجيل:* ${s.date}%0A%0A` +
                            `🔑 *كود الدخول المخصص لك:*%0A` +
                            `*${s.code}*%0A%0A` +
                            `ℹ️ _يرجى استخدام الكود أعلاه للوصول إلى محاضراتك وفصولك التعليمية بنجاح._`;

            const whatsappUrl = `https://api.whatsapp.com/send?phone=${s.phone}&text=${message}`;
            window.open(whatsappUrl, '_blank');
        }

        function refreshStudentsList() {
            const container = document.getElementById('students-list');
            if(!container) return;
            if(!db.students || db.students.length === 0) {
                container.innerHTML = `<p class="text-center text-xs text-slate-400 font-bold py-6">لا يوجد طلاب مسجلين حالياً.</p>`;
                return;
            }

            // جلب قيمة البحث من حقل الإدخال الجديد
            const searchInput = document.getElementById('student-search-input');
            const query = searchInput ? searchInput.value.trim().toLowerCase() : "";

            // فلترة الطلاب بناءً على الاسم المكتوب
            const filteredStudents = db.students.filter(s => s.name.toLowerCase().includes(query));

            if (filteredStudents.length === 0) {
                container.innerHTML = `<p class="text-center text-xs text-slate-400 font-bold py-6">لا توجد نتائج تطابق هذا الاسم.</p>`;
                return;
            }

            container.innerHTML = filteredStudents.map(s => `
                <div class="flex flex-col gap-2 p-4 bg-slate-50 rounded-2xl border border-slate-100 shadow-xs relative overflow-hidden">
                    <span class="absolute top-3 left-3 text-[9px] bg-green-100 text-green-600 px-2 py-0.5 rounded-full font-black">${s.status}</span>
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-full bg-sky-100 text-sky-600 flex items-center justify-center font-black text-sm">${s.name.charAt(0)}</div>
                        <div>
                            <p class="text-xs font-black text-slate-800">${s.name}</p>
                            <p class="text-[9px] text-slate-400">تاريخ التسجيل: ${s.date} | ${s.grade}</p>
                        </div>
                    </div>
                    <div class="text-[10px] text-slate-600 space-y-1 bg-white p-2.5 rounded-xl border border-slate-100 mt-1">
                        <p>📱 <b>هاتف الطالب:</b> ${s.phone}</p>
                        <p>👨‍👩‍👦 <b>ولي الأمر:</b> ${s.parent} (${s.parentPhone})</p>
                        <p>🎯 <b>نوع النظام / الدورة:</b> <span class="text-indigo-600 font-bold">[${s.type}]</span> ${s.courseName}</p>
                        <p class="pt-1 mt-1 border-t border-dashed border-slate-100 flex justify-between items-center">
                            <span>🔑 كود الدخول: <b class="text-sky-600 text-xs font-black select-all">${s.code}</b></span>
                            <button onclick="navigator.clipboard.writeText('${s.code}'); alert('تم نسخ كود الدخول')" class="text-[8px] bg-sky-50 text-sky-600 px-2 py-1 rounded-md font-bold">نسخ الكود</button>
                        </p>
                    </div>
                    <!-- حزمة أزرار تصدير وطباعة بطاقة الطالب المضافة حديثاً -->
                    <div class="grid grid-cols-2 gap-2 mt-2 pt-2 border-t border-slate-100">
                        <button onclick="printStudentCard(${s.id})" class="bg-sky-600 text-white text-[10px] py-2 px-3 rounded-xl font-black shadow-sm active:scale-95 transition-all text-center flex items-center justify-center gap-1">
                            📥 حفظ PDF / طباعة البطاقة
                        </button>
                        <button onclick="shareStudentWhatsApp(${s.id})" class="bg-emerald-600 text-white text-[10px] py-2 px-3 rounded-xl font-black shadow-sm active:scale-95 transition-all text-center flex items-center justify-center gap-1">
                            📱 إرسال عبر الواتساب
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function refreshCoursesList() {
            const container = document.getElementById('courses-list-container');
            if(!container) return;
            if(!db.courses || db.courses.length === 0) {
                container.innerHTML = `<p class="text-center text-xs text-slate-400 font-bold py-10">لا توجد دورات مضافة حالياً.</p>`;
                return;
            }
            container.innerHTML = db.courses.map(c => `
                <div class="bg-white p-5 rounded-[2rem] border border-slate-100 shadow-sm space-y-3">
                    <div class="flex justify-between items-start">
                        <h4 class="font-black text-sm text-slate-800">📚 دورتي: ${c.title}</h4>
                        <span class="bg-sky-50 text-sky-600 font-bold text-[9px] px-2 py-0.5 rounded-full">👥 ${c.studentCount} طالب</span>
                    </div>
                    <div class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-xl border border-slate-100/60">
                        <p>👨‍🏫 <b>الأستاذ:</b> ${c.teacher}</p>
                        <p>⏱️ <b>وقت بدء المحاضرة:</b> ${c.time}</p>
                        <p>⏳ <b>مدة المحاضرة:</b> ${c.duration} ساعة</p>
                        <p>📅 <b>الأيام المحددة:</b> ${c.days}</p>
                        <p>🚨 <b>التنبيه قبل 24 ساعة:</b> <span class="${c.alertStatus.includes('مفعل') ? 'text-amber-600 font-black' : 'text-slate-400'}">${c.alertStatus}</span></p>
                    </div>
                    <button onclick="sendAttendanceLog('${c.title}', '${c.teacher}')" class="w-full bg-emerald-600 text-white py-2.5 rounded-xl text-xs font-black shadow-md transition-all">
                        ✔ تسجيل حضور فوري للادارة
                    </button>
                </div>
            `).join('');
        }

        function sendAttendanceLog(courseTitle, teacherName) {
            const now = new Date();
            const daysOfWeek = ["الأحد", "الإثنين", "الثلاثاء", "الأربعاء", "الخميس", "الجمعة", "السبت"];
            const timestamp = `${daysOfWeek[now.getDay()]} - الساعة ${now.toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' })}`;
            const studentName = db.students[0] ? db.students[0].name : "كرار حيدر";

            if(!db.attendanceLogs) db.attendanceLogs = [];
            db.attendanceLogs.unshift({ student: studentName, course: courseTitle, teacher: teacherName, time: timestamp });

            document.getElementById('notif-badge').classList.remove('hidden');
            refreshUI();
            alert(`✅ تم إرسال تبليغ حضورك للإدارة بنجاح!`);
        }

        function refreshAttendanceLogs() {
            const container = document.getElementById('admin-attendance-logs');
            if(!container) return;
            if(!db.attendanceLogs || db.attendanceLogs.length === 0) {
                container.innerHTML = `<p class="text-slate-400 italic text-center py-2">لا توجد تبليغات حضور بعد</p>`;
                return;
            }
            container.innerHTML = db.attendanceLogs.map(log => `
                <div class="p-2.5 bg-emerald-50 border border-emerald-100 rounded-xl text-slate-700">
                    <p class="font-black text-xs text-emerald-700">👤 الطالب: ${log.student} (حاضر)</p>
                    <p class="text-[10px] mt-0.5">📖 دورة: <b>${log.course}</b> | الأستاذ: ${log.teacher}</p>
                    <p class="text-[9px] text-slate-400 text-left font-bold mt-1">🕒 تم التبليغ في: ${log.time}</p>
                </div>
            `).join('');
        }

        function showSection(id) {
            document.getElementById('home-view').classList.toggle('hidden', id !== 'home');
            document.getElementById('courses-view').classList.toggle('hidden', id !== 'courses');
            document.getElementById('admin-view').classList.toggle('hidden', id !== 'admin');
            
            const nh = document.getElementById('nav-home');
            const nc = document.getElementById('nav-courses');
            const na = document.getElementById('nav-admin');
            
            if(nh) nh.classList.toggle('text-sky-600', id === 'home');
            if(nc) nc.classList.toggle('text-sky-600', id === 'courses');
            if(na) na.classList.toggle('text-sky-600', id === 'admin');

            if (id === 'admin') {
                const badge = document.getElementById('notif-badge');
                if(badge) badge.classList.add('hidden');
            }
        }

        function openSubModal(sub) {
            const modal = document.getElementById('sub-modal');
            const body = document.getElementById('modal-body');
            document.getElementById('modal-title').innerText = sub;
            const list = db.teachers.filter(t => t.sub === sub);
            body.innerHTML = list.length ? list.map(t => `
                <div onclick="openTeacherProfile(${t.id})" class="bg-slate-50 p-4 rounded-2xl flex items-center gap-4 border border-slate-100 active:scale-95 transition-all">
                    <img src="${t.img}" class="w-12 h-12 rounded-xl object-cover border-2 border-white shadow-sm">
                    <div class="flex-1 text-sm font-black text-slate-800">${t.name}</div>
                    <div class="text-sky-600">➜</div>
                </div>
            `).join('') : '<p class="text-center text-[10px] text-slate-400 font-bold">لا يوجد مدرسين بعد</p>';
            modal.style.display = 'flex';
            setTimeout(() => modal.classList.add('modal-active'), 10);
        }

        function openTeacherProfile(id) {
            const t = db.teachers.find(t => t.id == id);
            document.getElementById('tp-name').innerText = t.name;
            document.getElementById('tp-sub').innerText = t.sub;
            document.getElementById('tp-avatar').src = t.img;
            
            const cont = document.getElementById('content-chapters');
            cont.innerHTML = "";

            if (!t.gradeData || Object.keys(t.gradeData).length === 0) {
                cont.innerHTML = `<p class="text-center text-xs text-slate-400 font-bold py-10">لم يتم نشر أي فصول أو محاضرات لهذا المدرس بعد.</p>`;
            } else {
                for (const grade in t.gradeData) {
                    let gradeHTML = `
                        <div class="space-y-3">
                            <div class="bg-slate-800 text-white px-4 py-2 rounded-2xl text-xs font-black w-max shadow-sm">🏫 ${grade}</div>
                    `;

                    for (const chapter in t.gradeData[grade]) {
                        const chapInfo = t.gradeData[grade][chapter];
                        
                        let lecturesListHTML = chapInfo.lectures.map(lec => `
                            <div class="flex items-center justify-between p-2.5 bg-white border border-slate-100 rounded-xl shadow-xs">
                                <span class="text-xs text-slate-700 font-bold">▶️ ${lec.num}</span>
                                <a href="${lec.video}" target="_blank" class="bg-red-50 hover:bg-red-100 text-red-600 px-3 py-1.5 rounded-xl text-[10px] font-black transition-all">مشاهدة 🎬</a>
                            </div>
                        `).join('');

                        if(chapInfo.lectures.length === 0) {
                            lecturesListHTML = `<p class="text-[10px] text-slate-400 italic text-center py-2">لا توجد محاضرات في هذا الفصل بعد</p>`;
                        }

                        gradeHTML += `
                            <div class="bg-slate-100/70 p-4 rounded-[2.2rem] border border-slate-200/50 space-y-3">
                                <div class="flex justify-between items-center">
                                    <h4 class="font-black text-xs text-slate-800">📁 ${chapter}</h4>
                                    ${chapInfo.pdf ? `<a href="${chapInfo.pdf}" download="${chapter}-الملزمة.pdf" class="bg-sky-600 text-white text-[9px] px-3 py-1 rounded-full font-bold shadow-sm">📄 تحميل الملزمة</a>` : ''}
                                </div>
                                <div class="space-y-2">
                                    ${lecturesListHTML}
                                </div>
                            </div>
                        `;
                    }

                    gradeHTML += `</div>`;
                    cont.innerHTML += gradeHTML;
                }
            }
            document.getElementById('teacher-profile-view').classList.remove('hidden');
        }

        function closeModal() { document.getElementById('sub-modal').style.display = 'none'; }
        function closeTeacherProfile() { document.getElementById('teacher-profile-view').classList.add('hidden'); }

        window.onload = refreshUI;
    </script>
</body>
</html>
