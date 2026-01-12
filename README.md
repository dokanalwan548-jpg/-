<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>حضانة رؤية أمل | Roaya Amal Academy</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Cairo', sans-serif;
            background: #f0fdfa;
        }
        .blob {
            position: absolute;
            width: 300px;
            height: 300px;
            background: #ccfbf1;
            filter: blur(80px);
            border-radius: 50%;
            z-index: -1;
        }
        .card-gradient {
            background: linear-gradient(135deg, #ffffff 0%, #f0fdfa 100%);
        }
    </style>
</head>

<body class="flex items-center justify-center min-h-screen p-4">

    <div class="blob top-10 right-10"></div>
    <div class="blob bottom-10 left-10"></div>

    <div class="max-w-md w-full bg-white rounded-[2rem] shadow-2xl overflow-hidden border-8 border-white relative">

        <!-- Header -->
        <div class="h-64 bg-teal-500 relative flex items-center justify-center overflow-hidden">
            <div class="absolute inset-0 opacity-20">
                <svg width="100%" height="100%" viewBox="0 0 100 100" preserveAspectRatio="none">
                    <path d="M0 100 C 20 0 50 0 100 100 Z" fill="white"></path>
                </svg>
            </div>

            <div class="text-center z-10">
                <div class="bg-white p-3 rounded-full inline-block mb-3 shadow-lg">
                    <img 
                        src="logo.png"
                        alt="Roaya Amal Academy Logo"
                        class="w-20 h-20 rounded-full object-contain"
                    />
                </div>
                <h1 class="text-white text-3xl font-black">حضانة رؤية أمل</h1>
                <p class="text-teal-100 font-bold mt-1">حيث يبدأ الحلم بخطوة</p>
            </div>
        </div>

        <!-- Content -->
        <div class="p-8 card-gradient">

            <div class="text-center mb-8">
                <span class="bg-orange-100 text-orange-600 px-4 py-1 rounded-full text-sm font-bold">
                    باب التقديم مفتوح الآن
                </span>
                <h2 class="text-gray-800 text-xl font-bold mt-4">
                    نستقبل أطفالنا بكل حب لنصنع مستقبلًا مشرقًا
                </h2>
            </div>

            <!-- Features -->
            <div class="grid grid-cols-2 gap-4 mb-8">
                <div class="bg-white p-3 rounded-2xl shadow text-center">🎨<p class="text-sm font-bold">أنشطة فنية</p></div>
                <div class="bg-white p-3 rounded-2xl shadow text-center">📚<p class="text-sm font-bold">تعليم تفاعلي</p></div>
                <div class="bg-white p-3 rounded-2xl shadow text-center">🧩<p class="text-sm font-bold">تنمية مهارات</p></div>
                <div class="bg-white p-3 rounded-2xl shadow text-center">🏃‍♂️<p class="text-sm font-bold">ألعاب حركية</p></div>
            </div>

            <!-- Services -->
            <ul class="space-y-3 mb-8 text-gray-600">
                <li>✔️ رعاية صحية وبيئة آمنة</li>
                <li>✔️ كادر تعليمي متخصص</li>
                <li>✔️ كاميرات مراقبة طوال اليوم</li>
            </ul>

            <!-- CTA -->
            <div class="bg-teal-600 p-4 rounded-2xl text-center text-white shadow-lg">
                <p class="font-bold mb-2">سجلي طفلك الآن واحصلي على خصم خاص</p>
                <a href="tel:01106699809" class="block text-sm">📞 01106699809</a>
                <p class="text-xs mt-2">📍 المرج – محمد نجيب – أمام مدرسة نور الضياء</p>
            </div>

        </div>

        <!-- Footer -->
        <div class="flex justify-between p-4 bg-teal-50 text-xs text-teal-500 font-bold">
            <span>Roaya Amal Academy</span>
            <span>© 2026</span>
        </div>

    </div>

</body>
</html>
