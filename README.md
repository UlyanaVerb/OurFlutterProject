<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🗣️ Чистая Речь - Приложение для замены слов-паразитов</title>
    <style>
        /* ОБЩИЕ СТИЛИ */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Arial, sans-serif;
        }

        :root {
            --primary: #4A00E0;      /* Индиго */
            --secondary: #8E2DE2;    /* Фиолетовый */
            --accent: #F80759;       /* Розовый */
            --success: #00B894;      /* Изумрудный */
            --warning: #FDCB6E;      /* Желтый */
            --danger: #D63031;       /* Красный */
            --background: #F8F9FA;   /* Светло-серый */
            --surface: #FFFFFF;      /* Белый */
            --text-primary: #2D3748; /* Темно-серый */
            --text-secondary: #718096; /* Серый */
            --border: #E2E8F0;      /* Светлая граница */
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            color: var(--text-primary);
        }

        /* КОНТЕЙНЕР ПРИЛОЖЕНИЯ */
        .app-container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 24px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
            min-height: 90vh;
        }

        /* ШАПКА */
        .header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 40px 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 30px 30px;
            animation: float 20s linear infinite;
        }

        @keyframes float {
            0% { transform: translate(0, 0) rotate(0deg); }
            100% { transform: translate(-30px, -30px) rotate(360deg); }
        }

        .header h1 {
            font-size: 42px;
            margin-bottom: 10px;
            font-weight: 800;
            position: relative;
            text-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 18px;
            opacity: 0.9;
            position: relative;
        }

        /* НАВИГАЦИЯ */
        .nav-tabs {
            display: flex;
            background: var(--surface);
            border-bottom: 2px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        .tab {
            flex: 1;
            padding: 20px;
            text-align: center;
            cursor: pointer;
            font-weight: 600;
            font-size: 16px;
            transition: all 0.3s ease;
            border-bottom: 3px solid transparent;
            color: var(--text-secondary);
        }

        .tab:hover {
            background: var(--background);
            color: var(--primary);
        }

        .tab.active {
            color: var(--primary);
            border-bottom-color: var(--primary);
            background: linear-gradient(to top, rgba(74,0,224,0.1), transparent);
        }

        /* СОДЕРЖАНИЕ ВКЛАДОК */
        .tab-content {
            padding: 30px;
            display: none;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .tab-content.active {
            display: block;
        }

        /* КАРТОЧКИ СЛОВ */
        .word-card {
            background: var(--surface);
            border: 2px solid var(--border);
            border-radius: 16px;
            padding: 25px;
            margin-bottom: 20px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .word-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            border-color: var(--primary);
        }

        .word-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 5px;
            height: 100%;
            background: linear-gradient(to bottom, var(--primary), var(--secondary));
        }

        .word-header {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }

        .word-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 24px;
            font-weight: bold;
            margin-right: 20px;
            box-shadow: 0 5px 15px rgba(74,0,224,0.3);
        }

        .word-info h3 {
            font-size: 22px;
            margin-bottom: 5px;
            color: var(--text-primary);
            font-weight: 700;
        }

        .word-info p {
            color: var(--text-secondary);
            font-size: 14px;
        }

        .word-synonyms {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 20px;
        }

        .synonym-tag {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 10px 18px;
            border-radius: 25px;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
        }

        .synonym-tag:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(74,0,224,0.3);
            border-color: white;
        }

        /* КАРТОЧКИ СТАТИСТИКИ */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 30px;
            border-radius: 20px;
            position: relative;
            overflow: hidden;
            transition: transform 0.3s;
        }

        .stat-card:hover {
            transform: translateY(-5px);
        }

        .stat-card:nth-child(2) {
            background: linear-gradient(135deg, var(--secondary), var(--accent));
        }

        .stat-card:nth-child(3) {
            background: linear-gradient(135deg, var(--accent), #FF8E53);
        }

        .stat-card h3 {
            font-size: 16px;
            opacity: 0.9;
            margin-bottom: 15px;
            font-weight: 600;
        }

        .stat-card .number {
            font-size: 42px;
            font-weight: 800;
            margin-bottom: 10px;
            text-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .stat-card p {
            font-size: 14px;
            opacity: 0.9;
        }

        /* КНОПКИ */
        .btn {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            border: none;
            padding: 18px 35px;
            border-radius: 15px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            box-shadow: 0 5px 20px rgba(74,0,224,0.3);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(74,0,224,0.4);
        }

        .btn:active {
            transform: translateY(-1px);
        }

        .btn-outline {
            background: white;
            color: var(--primary);
            border: 2px solid var(--primary);
            box-shadow: none;
        }

        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }

        /* ФОРМЫ */
        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            margin-bottom: 10px;
            font-weight: 600;
            color: var(--text-primary);
            font-size: 16px;
        }

        .form-control {
            width: 100%;
            padding: 18px;
            border: 2px solid var(--border);
            border-radius: 12px;
            font-size: 16px;
            transition: all 0.3s;
            background: var(--surface);
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(74,0,224,0.1);
            background: white;
        }

        /* ДЕМО-ЧАТ */
        .chat-demo {
            background: var(--surface);
            border: 2px solid var(--border);
            border-radius: 20px;
            padding: 25px;
            margin-top: 30px;
            max-height: 400px;
            overflow-y: auto;
        }

        .message {
            padding: 15px 20px;
            margin-bottom: 15px;
            border-radius: 15px;
            max-width: 85%;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: translateX(-20px); }
            to { opacity: 1; transform: translateX(0); }
        }

        .message.user {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            margin-left: auto;
            border-bottom-right-radius: 5px;
        }

        .message.suggestion {
            background: var(--background);
            border-left: 5px solid var(--accent);
            border-bottom-left-radius: 5px;
        }

        /* СВИТЧЕР */
        .switch {
            position: relative;
            display: inline-block;
            width: 60px;
            height: 34px;
        }

        .switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }

        .slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: #ccc;
            transition: .4s;
            border-radius: 34px;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 26px;
            width: 26px;
            left: 4px;
            bottom: 4px;
            background-color: white;
            transition: .4s;
            border-radius: 50%;
        }

        input:checked + .slider {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
        }

        input:checked + .slider:before {
            transform: translateX(26px);
        }

        /* ПУСТОЕ СОСТОЯНИЕ */
        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: var(--text-secondary);
        }

        .empty-state i {
            font-size: 80px;
            margin-bottom: 20px;
            color: var(--border);
        }

        /* ФУТЕР */
        .footer {
            text-align: center;
            padding: 25px;
            color: var(--text-secondary);
            font-size: 14px;
            border-top: 1px solid var(--border);
            background: var(--background);
        }

        /* АДАПТИВНОСТЬ */
        @media (max-width: 768px) {
            .header h1 {
                font-size: 32px;
            }
            
            .nav-tabs {
                flex-wrap: wrap;
            }
            
            .tab {
                flex: 1 0 50%;
                padding: 15px;
                font-size: 14px;
            }
            
            .stats-grid {
                grid-template-columns: 1fr;
            }
            
            .word-header {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .word-icon {
                margin-bottom: 15px;
            }
            
            .btn {
                width: 100%;
            }
        }

        @media (max-width: 480px) {
            body {
                padding: 10px;
            }
            
            .tab-content {
                padding: 20px;
            }
            
            .header {
                padding: 30px 20px;
            }
            
            .word-card {
                padding: 20px;
            }
            
            .stat-card {
                padding: 20px;
            }
        }

        /* АНИМАЦИИ */
        .pulse {
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        /* ПРОГРЕСС БАР */
        .progress-bar {
            height: 8px;
            background: var(--border);
            border-radius: 4px;
            overflow: hidden;
            margin: 20px 0;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            border-radius: 4px;
            transition: width 1s ease;
        }

        /* УВЕДОМЛЕНИЯ */
        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            border-left: 5px solid var(--success);
            transform: translateX(150%);
            transition: transform 0.5s ease;
            z-index: 1000;
            max-width: 350px;
        }

        .notification.show {
            transform: translateX(0);
        }
    </style>
</head>
<body>
    <div class="app-container">
        <!-- ШАПКА -->
        <div class="header">
            <h1>🗣️ Чистая Речь</h1>
            <p>Избавляемся от слов-паразитов • Говори красиво и уверенно</p>
        </div>

        <!-- НАВИГАЦИЯ -->
        <div class="nav-tabs">
            <div class="tab active" onclick="switchTab('home')">🏠 Главная</div>
            <div class="tab" onclick="switchTab('words')">📝 Мои слова</div>
            <div class="tab" onclick="switchTab('add')">➕ Добавить слово</div>
            <div class="tab" onclick="switchTab('demo')">🎯 Демо</div>
            <div class="tab" onclick="switchTab('stats')">📊 Статистика</div>
        </div>

        <!-- ВКЛАДКА 1: ГЛАВНАЯ -->
        <div id="home" class="tab-content active">
            <h2 style="margin-bottom: 20px;">Добро пожаловать! 👋</h2>
            <p style="margin-bottom: 30px; color: var(--text-secondary); font-size: 16px;">
                Это приложение поможет вам избавиться от слов-паразитов и обогатить свою речь.
                Все данные хранятся локально в вашем браузере.
            </p>

            <div class="stats-grid">
                <div class="stat-card">
                    <h3>📈 Активных слов</h3>
                    <div class="number" id="activeWordsCount">6</div>
                    <p>Отслеживается сейчас</p>
                </div>
                <div class="stat-card">
                    <h3>✨ Всего замен</h3>
                    <div class="number" id="totalReplacements">127</div>
                    <p>Улучшений вашей речи</p>
                </div>
                <div class="stat-card">
                    <h3>🏆 Дней подряд</h3>
                    <div class="number">14</div>
                    <p>Активного использования</p>
                </div>
            </div>

            <div style="margin-top: 40px; padding: 30px; background: linear-gradient(135deg, rgba(74,0,224,0.1), rgba(142,45,226,0.1)); border-radius: 20px;">
                <h3 style="margin-bottom: 15px;">🎯 Как это работает?</h3>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; margin-top: 20px;">
                    <div>
                        <div style="background: var(--primary); color: white; width: 50px; height: 50px; border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 24px; margin-bottom: 15px;">1</div>
                        <h4 style="margin-bottom: 8px;">Добавьте слова</h4>
                        <p style="color: var(--text-secondary); font-size: 14px;">Добавьте слова-паразиты, которые хотите заменить</p>
                    </div>
                    <div>
                        <div style="background: var(--secondary); color: white; width: 50px; height: 50px; border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 24px; margin-bottom: 15px;">2</div>
                        <h4 style="margin-bottom: 8px;">Анализируйте</h4>
                        <p style="color: var(--text-secondary); font-size: 14px;">Приложение находит слова-паразиты в вашем тексте</p>
                    </div>
                    <div>
                        <div style="background: var(--accent); color: white; width: 50px; height: 50px; border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 24px; margin-bottom: 15px;">3</div>
                        <h4 style="margin-bottom: 8px;">Получайте подсказки</h4>
                        <p style="color: var(--text-secondary); font-size: 14px;">Система предложит контекстные синонимы</p>
                    </div>
                    <div>
                        <div style="background: var(--success); color: white; width: 50px; height: 50px; border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 24px; margin-bottom: 15px;">4</div>
                        <h4 style="margin-bottom: 8px;">Следите за прогрессом</h4>
                        <p style="color: var(--text-secondary); font-size: 14px;">Статистика покажет ваш прогресс</p>
                    </div>
                </div>
            </div>

            <button class="btn" onclick="switchTab('demo')" style="margin-top: 40px; width: 100%;">
                🚀 Попробовать демо-версию
            </button>
        </div>

        <!-- ВКЛАДКА 2: МОИ СЛОВА -->
        <div id="words" class="tab-content">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 25px;">
                <h2>📚 Мои слова-паразиты</h2>
                <button class="btn" onclick="switchTab('add')">
                    <span style="font-size: 20px;">+</span> Добавить новое
                </button>
            </div>

            <div id="wordsList">
                <!-- Слова будут добавляться здесь через JavaScript -->
            </div>

            <div id="emptyWords" class="empty-state" style="display: none;">
                <div style="font-size: 80px; margin-bottom: 20px;">📝</div>
                <h3 style="margin-bottom: 10px; color: var(--text-primary);">Пока нет слов</h3>
                <p style="color: var(--text-secondary); margin-bottom: 25px;">Добавьте свои первые слова-паразиты для отслеживания</p>
                <button class="btn" onclick="switchTab('add')">
                    <span style="font-size: 20px;">+</span> Добавить первое слово
                </button>
            </div>
        </div>

        <!-- ВКЛАДКА 3: ДОБАВИТЬ СЛОВО -->
        <div id="add" class="tab-content">
            <h2 style="margin-bottom: 30px;">➕ Добавить новое слово</h2>
            
            <div class="form-group">
                <label for="wordInput">Слово или фраза</label>
                <input type="text" id="wordInput" class="form-control" placeholder="например: короче">
            </div>

            <div class="form-group">
                <label for="synonymsInput">Синонимы для замены (через запятую)</label>
                <textarea id="synonymsInput" class="form-control" rows="3" placeholder="кратко, сокращенно, в двух словах"></textarea>
            </div>

            <div class="form-group">
                <label for="categorySelect">Категория</label>
                <select id="categorySelect" class="form-control">
                    <option value="наречие">Наречие</option>
                    <option value="частица">Частица</option>
                    <option value="междометие">Междометие</option>
                    <option value="фраза">Фраза</option>
                    <option value="другое">Другое</option>
                </select>
            </div>

            <div class="form-group">
                <label style="display: flex; align-items: center; gap: 10px;">
                    <span>Включить отслеживание</span>
                    <label class="switch">
                        <input type="checkbox" id="activeToggle" checked>
                        <span class="slider"></span>
                    </label>
                </label>
            </div>

            <div style="display: flex; gap: 15px; margin-top: 40px;">
                <button class="btn" onclick="addNewWord()" style="flex: 1;">
                    💾 Сохранить слово
                </button>
                <button class="btn btn-outline" onclick="switchTab('words')" style="flex: 1;">
                    ↩️ Назад к списку
                </button>
            </div>

            <div style="margin-top: 40px; padding: 20px; background: var(--background); border-radius: 15px;">
                <h4 style="margin-bottom: 15px;">💡 Примеры для вдохновения:</h4>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px;">
                    <div style="padding: 15px; background: white; border-radius: 10px; cursor: pointer;" onclick="fillExample('короче', 'кратко, сокращенно, в двух словах')">
                        <div style="font-weight: bold; margin-bottom: 5px;">короче</div>
                        <div style="font-size: 13px; color: var(--text-secondary);">кратко, сокращенно...</div>
                    </div>
                    <div style="padding: 15px; background: white; border-radius: 10px; cursor: pointer;" onclick="fillExample('типа', 'например, вроде, как')">
                        <div style="font-weight: bold; margin-bottom: 5px;">типа</div>
                        <div style="font-size: 13px; color: var(--text-secondary);">например, вроде...</div>
                    </div>
                    <div style="padding: 15px; background: white; border-radius: 10px; cursor: pointer;" onclick="fillExample('как бы', 'словно, будто, в некотором роде')">
                        <div style="font-weight: bold; margin-bottom: 5px;">как бы</div>
                        <div style="font-size: 13px; color: var(--text-secondary);">словно, будто...</div>
                    </div>
                    <div style="padding: 15px; background: white; border-radius: 10px; cursor: pointer;" onclick="fillExample('ну', 'итак, так, значит')">
                        <div style="font-weight: bold; margin-bottom: 5px;">ну</div>
                        <div style="font-size: 13px; color: var(--text-secondary);">итак, так, значит</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ВКЛАДКА 4: ДЕМО -->
        <div id="demo" class="tab-content">
            <h2 style="margin-bottom: 20px;">🎯 Демонстрация работы</h2>
            <p style="margin-bottom: 25px; color: var(--text-secondary);">
                Введите текст с словами-паразитами, и система предложит варианты замены:
            </p>

            <div class="form-group">
                <label for="messageInput">Ваше сообщение:</label>
                <textarea id="messageInput" class="form-control" rows="4" placeholder="Например: Короче, я типа передумал насчет вчерашнего, это самое..."></textarea>
            </div>

            <div style="display: flex; gap: 15px; margin-bottom: 30px;">
                <button class="btn" onclick="analyzeMessage()" style="flex: 1;">
                    🔍 Проанализировать текст
                </button>
                <button class="btn btn-outline" onclick="clearDemo()" style="flex: 1;">
                    🗑️ Очистить
                </button>
            </div>

            <div class="chat-demo" id="chatDemo">
                <h4 style="margin-bottom: 20px;">💬 Результат анализа:</h4>
                <div id="analysisResult">
                    <div class="message suggestion">
                        👋 Введите текст выше и нажмите "Проанализировать"
                    </div>
                </div>
            </div>

            <div style="margin-top: 30px; padding: 20px; background: linear-gradient(135deg, rgba(248,7,89,0.1), rgba(142,45,226,0.1)); border-radius: 15px;">
                <h4 style="margin-bottom: 15px;">📋 Примеры для тестирования:</h4>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 15px;">
                    <div style="padding: 15px; background: white; border-radius: 10px; cursor: pointer;" onclick="setExample('Короче, завтра встреча в офисе в 10 утра')">
                        <div style="font-weight: bold; margin-bottom: 5px;">Рабочий контекст</div>
                        <div style="font-size: 13px; color: var(--text-secondary);">"Короче, завтра встреча в офисе..."</div>
                    </div>
                    <div style="padding: 15px; background: white; border-radius: 10px; cursor: pointer;" onclick="setExample('Типа, я не совсем понял это задание')">
                        <div style="font-weight: bold; margin-bottom: 5px;">Учебный контекст</div>
                        <div style="font-size: 13px; color: var(--text-secondary);">"Типа, я не совсем понял..."</div>
                    </div>
                    <div style="padding: 15px; background: white; border-radius: 10px; cursor: pointer;" onclick="setExample('Ну, это самое, как бы не очень получилось')">
                        <div style="font-weight: bold; margin-bottom: 5px;">Неуверенное высказывание</div>
                        <div style="font-size: 13px; color: var(--text-secondary);">"Ну, это самое, как бы..."</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ВКЛАДКА 5: СТАТИСТИКА -->
        <div id="stats" class="tab-content">
            <h2 style="margin-bottom: 25px;">📊 Ваша статистика</h2>
            
            <div class="stats-grid">
                <div class="stat-card">
                    <h3>📝 Всего слов</h3>
                    <div class="number" id="statsTotalWords">0</div>
                    <p>В вашей базе</p>
                </div>
                <div class="stat-card">
                    <h3>✨ Успешных замен</h3>
                    <div class="number" id="statsReplacements">0</div>
                    <p>За все время</p>
                </div>
                <div class="stat-card">
                    <h3>📅 Активных дней</h3>
                    <div class="number" id="statsActiveDays">0</div>
                    <p>Подряд</p>
                </div>
            </div>

            <div style="margin-top: 40px; padding: 25px; background: var(--surface); border-radius: 20px; border: 2px solid var(--border);">
                <h3 style="margin-bottom: 20px;">📈 Прогресс за неделю</h3>
                <div class="progress-bar">
                    <div class="progress-fill" id="weekProgress" style="width: 65%;"></div>
                </div>
                <div style="display: flex; justify-content: space-between; margin-top: 10px;">
                    <span>Начало недели</span>
                    <span>65% завершено</span>
                    <span>Конец недели</span>
                </div>
            </div>

            <div style="margin-top: 40px; padding: 25px; background: var(--surface); border-radius: 20px; border: 2px solid var(--border);">
                <h3 style="margin-bottom: 20px;">🏆 Топ слов-паразитов</h3>
                <div id="topWordsList">
                    <!-- Топ слов через JS -->
                </div>
            </div>

            <div style="margin-top: 40px; padding: 25px; background: linear-gradient(135deg, rgba(0,184,148,0.1), rgba(253,203,110,0.1)); border-radius: 20px;">
                <h3 style="margin-bottom: 15px;">🎖️ Ваши достижения</h3>
                <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 20px; margin-top: 20px;">
                    <div style="text-align: center; padding: 20px; background: white; border-radius: 15px;">
                        <div style="font-size: 40px; margin-bottom: 10px;">🥇</div>
                        <div style="font-weight: bold; margin-bottom: 5px;">Новичок</div>
                        <div style="font-size: 12px; color: var(--text-secondary);">Первое слово</div>
                    </div>
                    <div style="text-align: center; padding: 20px; background: white; border-radius: 15px;">
                        <div style="font-size: 40px; margin-bottom: 10px;">🎯</div>
                        <div style="font-weight: bold; margin-bottom: 5px;">10 замен</div>
                        <div style="font-size: 12px; color: var(--text-secondary);">Начало пути</div>
                    </div>
                    <div style="text-align: center; padding: 20px; background: white; border-radius: 15px;">
                        <div style="font-size: 40px; margin-bottom: 10px;">📚</div>
                        <div style="font-weight: bold; margin-bottom: 5px;">5 слов</div>
                        <div style="font-size: 12px; color: var(--text-secondary);">Коллекционер</div>
                    </div>
                </div>
            </div>

            <button class="btn" onclick="resetStatistics()" style="margin-top: 30px; width: 100%; background: linear-gradient(135deg, var(--danger), #FF6B6B);">
                🔄 Сбросить статистику
            </button>
        </div>

        <!-- ФУТЕР -->
        <div class="footer">
            <p>🗣️ Чистая Речь • Версия 1.0 • Все данные хранятся локально в вашем браузере</p>
            <p style="margin-top: 10px; font-size: 13px; opacity: 0.8;">
                💡 Совет дня: "Говорите медленнее и осознанно — это уменьшит количество слов-паразитов"
            </p>
        </div>
    </div>

    <!-- УВЕДОМЛЕНИЕ -->
    <div class="notification" id="notification">
        <div style="font-size: 24px; margin-bottom: 10px;">✅</div>
        <div id="notificationText">Слово успешно добавлено!</div>
    </div>

    <script>
        // ДАННЫЕ ПРИЛОЖЕНИЯ
        let parasiteWords = [
            {
                id: 1,
                word: "короче",
                synonyms: ["кратко", "
