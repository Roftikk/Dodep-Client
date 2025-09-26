<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dodep Client - Управление подпиской</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            padding: 20px;
        }
        
        .container {
            width: 100%;
            max-width: 1000px;
            background: rgba(0, 0, 0, 0.7);
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }
        
        .header {
            background: rgba(0, 0, 0, 0.8);
            padding: 20px;
            text-align: center;
            border-bottom: 2px solid #fdbb2d;
            position: relative;
        }
        
        .logo {
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 10px;
        }
        
        .logo-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(45deg, #fdbb2d, #b21f1f);
            border-radius: 50%;
            margin-right: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 20px;
        }
        
        h1 {
            font-size: 28px;
            margin-bottom: 5px;
            background: linear-gradient(to right, #fdbb2d, #b21f1f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .subtitle {
            color: #aaa;
            font-size: 14px;
        }
        
        .discord-link {
            position: absolute;
            right: 20px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 30px;
            color: #5865F2;
            cursor: pointer;
        }
        
        .content {
            padding: 30px;
        }
        
        .auth-section {
            text-align: center;
            margin-bottom: 30px;
        }
        
        .auth-tabs {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 1px solid #444;
        }
        
        .auth-tab {
            flex: 1;
            padding: 12px;
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: white;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .auth-tab.active {
            background: rgba(253, 187, 45, 0.2);
            border-bottom: 2px solid #fdbb2d;
        }
        
        .auth-form {
            display: flex;
            flex-direction: column;
            gap: 15px;
            max-width: 350px;
            margin: 0 auto;
        }
        
        input, select {
            padding: 12px;
            border: none;
            border-radius: 5px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
            font-size: 16px;
        }
        
        input::placeholder {
            color: #aaa;
        }
        
        .auth-btn {
            padding: 12px;
            border: none;
            border-radius: 5px;
            background: linear-gradient(to right, #4CAF50, #45a049);
            color: white;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .auth-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .key-generator {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 20px;
            margin-top: 20px;
            text-align: center;
        }
        
        .key-controls {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 15px;
        }
        
        .key-input {
            padding: 10px;
            border: none;
            border-radius: 5px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .key-action-btn {
            padding: 10px 15px;
            border: none;
            border-radius: 5px;
            background: linear-gradient(to right, #2196F3, #0b7dda);
            color: white;
            cursor: pointer;
        }
        
        .generated-keys {
            max-height: 150px;
            overflow-y: auto;
            margin-top: 15px;
            text-align: left;
        }
        
        .key-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 8px;
            background: rgba(0, 0, 0, 0.3);
            margin-bottom: 5px;
            border-radius: 5px;
            font-size: 14px;
        }
        
        .loader-section {
            text-align: center;
            margin-bottom: 30px;
        }
        
        .loader {
            width: 80px;
            height: 80px;
            margin: 0 auto 20px;
            position: relative;
        }
        
        .loader-circle {
            width: 100%;
            height: 100%;
            border: 5px solid transparent;
            border-top: 5px solid #fdbb2d;
            border-radius: 50%;
            animation: spin 1.5s linear infinite;
        }
        
        .loader-inner {
            position: absolute;
            top: 10px;
            left: 10px;
            right: 10px;
            bottom: 10px;
            border: 5px solid transparent;
            border-bottom: 5px solid #b21f1f;
            border-radius: 50%;
            animation: spin-reverse 1s linear infinite;
        }
        
        .loader-text {
            font-size: 18px;
            margin-top: 15px;
        }
        
        .subscription-section {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 20px;
            margin-top: 20px;
        }
        
        .user-info {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .user-details {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .user-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(45deg, #fdbb2d, #b21f1f);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            font-weight: bold;
        }
        
        .user-role {
            padding: 3px 10px;
            border-radius: 15px;
            font-size: 12px;
            font-weight: bold;
        }
        
        .role-user { background: #6c757d; }
        .role-helper { background: #17a2b8; }
        .role-moder { background: #ffc107; color: #000; }
        .role-admin { background: #dc3545; }
        .role-developer { background: #6f42c1; }
        
        .subscription-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .status {
            display: flex;
            align-items: center;
        }
        
        .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            margin-right: 10px;
        }
        
        .active {
            background-color: #4CAF50;
        }
        
        .inactive {
            background-color: #f44336;
        }
        
        .subscription-info {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 20px;
        }
        
        .info-item {
            background: rgba(0, 0, 0, 0.3);
            padding: 15px;
            border-radius: 8px;
        }
        
        .info-label {
            font-size: 12px;
            color: #aaa;
            margin-bottom: 5px;
        }
        
        .info-value {
            font-size: 16px;
            font-weight: bold;
        }
        
        .controls {
            display: flex;
            justify-content: space-between;
            gap: 10px;
        }
        
        button {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 5px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .renew-btn {
            background: linear-gradient(to right, #4CAF50, #45a049);
            color: white;
        }
        
        .upgrade-btn {
            background: linear-gradient(to right, #2196F3, #0b7dda);
            color: white;
        }
        
        .cancel-btn {
            background: linear-gradient(to right, #f44336, #d32f2f);
            color: white;
        }
        
        .admin-btn {
            background: linear-gradient(to right, #9C27B0, #7B1FA2);
            color: white;
            margin-top: 10px;
        }
        
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .progress-container {
            margin-top: 20px;
        }
        
        .progress-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 5px;
        }
        
        .progress-bar {
            height: 10px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 5px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background: linear-gradient(to right, #fdbb2d, #b21f1f);
            border-radius: 5px;
            transition: width 0.5s;
        }
        
        .admin-panel {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 20px;
            margin-top: 20px;
        }
        
        .admin-tabs {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 1px solid #444;
        }
        
        .admin-tab {
            padding: 10px 15px;
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: white;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .admin-tab.active {
            background: rgba(253, 187, 45, 0.2);
            border-bottom: 2px solid #fdbb2d;
        }
        
        .admin-controls {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-bottom: 15px;
        }
        
        .admin-input {
            padding: 10px;
            border: none;
            border-radius: 5px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .admin-select {
            padding: 10px;
            border: none;
            border-radius: 5px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
        }
        
        .admin-action-btn {
            padding: 10px 15px;
            border: none;
            border-radius: 5px;
            background: linear-gradient(to right, #2196F3, #0b7dda);
            color: white;
            cursor: pointer;
        }
        
        .users-list, .keys-list {
            max-height: 300px;
            overflow-y: auto;
            margin-top: 15px;
        }
        
        .user-item, .key-item-admin {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px;
            background: rgba(0, 0, 0, 0.3);
            margin-bottom: 5px;
            border-radius: 5px;
        }
        
        .user-info-admin {
            display: flex;
            flex-direction: column;
        }
        
        .user-subscription {
            font-size: 12px;
            color: #aaa;
        }
        
        .user-actions {
            display: flex;
            gap: 5px;
        }
        
        .small-btn {
            padding: 5px 10px;
            border: none;
            border-radius: 3px;
            background: rgba(255, 255, 255, 0.2);
            color: white;
            cursor: pointer;
            font-size: 12px;
        }
        
        .hidden {
            display: none;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        @keyframes spin-reverse {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(-360deg); }
        }
        
        @media (max-width: 768px) {
            .subscription-info, .admin-controls, .key-controls {
                grid-template-columns: 1fr;
            }
            
            .controls {
                flex-direction: column;
            }
            
            .user-info {
                flex-direction: column;
                align-items: flex-start;
                gap: 10px;
            }
            
            .discord-link {
                position: static;
                transform: none;
                margin-top: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="logo">
                <div class="logo-icon">D</div>
                <h1>Dodep Client</h1>
            </div>
            <div class="subtitle" id="subtitle">Управление вашей подпиской</div>
            <div class="discord-link" title="Наш Discord сервер">
                <i class="fab fa-discord"></i>
            </div>
        </div>
        
        <div class="content">
            <!-- Форма авторизации -->
            <div class="auth-section" id="authSection">
                <div class="auth-tabs">
                    <button class="auth-tab active" id="loginTab">Вход</button>
                    <button class="auth-tab" id="registerTab">Регистрация</button>
                </div>
                
                <!-- Форма входа -->
                <div class="auth-form" id="loginForm">
                    <input type="text" id="loginUsername" placeholder="Логин">
                    <input type="text" id="loginKey" placeholder="Ключ активации">
                    <button class="auth-btn" id="loginBtn">Войти</button>
                </div>
                
                <!-- Форма регистрации -->
                <div class="auth-form hidden" id="registerForm">
                    <input type="text" id="regUsername" placeholder="Придумайте логин">
                    <input type="text" id="regKey" placeholder="Ключ активации">
                    <button class="auth-btn" id="registerBtn">Зарегистрироваться</button>
                </div>
                
                <div class="demo-accounts">
                    <p style="margin-top: 15px; font-size: 12px; color: #aaa;">
                        Демо-аккаунт разработчика: RoftikDEV / 123123
                    </p>
                </div>
            </div>
            
            <!-- Лоадер -->
            <div class="loader-section hidden" id="loaderSection">
                <div class="loader">
                    <div class="loader-circle"></div>
                    <div class="loader-inner"></div>
                </div>
                <div class="loader-text">Загрузка данных подписки...</div>
            </div>
            
            <!-- Панель подписки -->
            <div class="subscription-section hidden" id="subscriptionSection">
                <div class="user-info">
                    <div class="user-details">
                        <div class="user-avatar" id="userAvatar">R</div>
                        <div>
                            <h3 id="userName">RoftikDEV</h3>
                            <span class="user-role role-developer" id="userRole">Developer</span>
                        </div>
                    </div>
                    <button class="auth-btn" id="logoutBtn">Выйти</button>
                </div>
                
                <div class="subscription-header">
                    <h2>Ваша подписка</h2>
                    <div class="status">
                        <div class="status-dot active" id="statusDot"></div>
                        <span id="statusText">Активна</span>
                    </div>
                </div>
                
                <div class="subscription-info">
                    <div class="info-item">
                        <div class="info-label">Тип подписки</div>
                        <div class="info-value" id="subscriptionType">Навсегда</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Стоимость</div>
                        <div class="info-value" id="subscriptionPrice">Бесплатно</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Дата окончания</div>
                        <div class="info-value" id="endDate">Никогда</div>
                    </div>
                    <div class="info-item">
                        <div class="info-label">Осталось дней</div>
                        <div class="info-value" id="daysLeft">∞</div>
                    </div>
                </div>
                
                <div class="progress-container">
                    <div class="progress-label">
                        <span>Прогресс подписки</span>
                        <span id="progressPercent">100%</span>
                    </div>
                    <div class="progress-bar">
                        <div class="progress" id="progressBar" style="width: 100%"></div>
                    </div>
                </div>
                
                <div class="controls">
                    <button class="renew-btn" id="renewBtn">Продлить</button>
                    <button class="upgrade-btn" id="upgradeBtn">Улучшить</button>
                    <button class="cancel-btn" id="cancelBtn">Отменить</button>
                </div>
                
                <button class="admin-btn hidden" id="adminPanelBtn">Админ-панель</button>
                <button class="admin-btn hidden" id="keyGeneratorBtn">Генератор ключей</button>
            </div>
            
            <!-- Админ-панель -->
            <div class="admin-panel hidden" id="adminPanel">
                <h2>Панель управления</h2>
                
                <div class="admin-tabs">
                    <button class="admin-tab active" data-tab="users">Пользователи</button>
                    <button class="admin-tab" data-tab="subscriptions">Подписки</button>
                    <button class="admin-tab" data-tab="roles">Роли</button>
                </div>
                
                <!-- Вкладка пользователей -->
                <div class="admin-tab-content" id="usersTab">
                    <div class="admin-controls">
                        <input type="text" id="adminUsername" class="admin-input" placeholder="Логин пользователя">
                        <select id="userRoleSelect" class="admin-select">
                            <option value="user">Пользователь</option>
                            <option value="helper">Хелпер</option>
                            <option value="moder">Модератор</option>
                            <option value="admin">Администратор</option>
                        </select>
                        <button class="admin-action-btn" id="setRoleBtn">Установить роль</button>
                        <button class="admin-action-btn" id="deleteUserBtn" style="background:linear-gradient(to right, #f44336, #d32f2f)">Удалить пользователя</button>
                    </div>
                    
                    <h3>Список пользователей</h3>
                    <div class="users-list" id="usersList">
                        <!-- Список пользователей будет заполняться динамически -->
                    </div>
                </div>
                
                <!-- Вкладка подписок -->
                <div class="admin-tab-content hidden" id="subscriptionsTab">
                    <div class="admin-controls">
                        <input type="text" id="subUsername" class="admin-input" placeholder="Логин пользователя">
                        <select id="subscriptionAction" class="admin-select">
                            <option value="add">Выдать подписку</option>
                            <option value="remove">Удалить подписку</option>
                            <option value="extend">Продлить подписку</option>
                        </select>
                        <select id="subscriptionTypeAdmin" class="admin-select">
                            <option value="basic">Базовый (30 дней)</option>
                            <option value="premium">Премиум (60 дней)</option>
                            <option value="pro">Про (90 дней)</option>
                            <option value="forever">Навсегда</option>
                        </select>
                        <input type="number" id="daysCount" class="admin-input" placeholder="Дней" value="30" min="1">
                        <button class="admin-action-btn" id="applySubscriptionBtn">Применить</button>
                    </div>
                </div>
                
                <!-- Вкладка ролей -->
                <div class="admin-tab-content hidden" id="rolesTab">
                    <h3>Иерархия ролей</h3>
                    <div class="subscription-info">
                        <div class="info-item">
                            <div class="info-label">Developer</div>
                            <div class="info-value">Полный доступ ко всем функциям</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Admin</div>
                            <div class="info-value">Управление пользователями, подписками и ролями</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Moderator</div>
                            <div class="info-value">Управление подписками, просмотр пользователей</div>
                        </div>
                        <div class="info-item">
                            <div class="info-label">Helper</div>
                            <div class="info-value">Просмотр пользователей, ограниченное управление</div>
                        </div>
                    </div>
                </div>
                
                <button class="admin-action-btn" id="backToUserBtn" style="margin-top: 15px; background: linear-gradient(to right, #4CAF50, #45a049);">Вернуться в панель пользователя</button>
            </div>
            
            <!-- Генератор ключей -->
            <div class="admin-panel hidden" id="keyGeneratorPanel">
                <h2>Генератор ключей активации</h2>
                
                <div class="admin-controls">
                    <select id="keyType" class="admin-select">
                        <option value="basic">Базовый (30 дней)</option>
                        <option value="premium">Премиум (60 дней)</option>
                        <option value="pro">Про (90 дней)</option>
                        <option value="forever">Навсегда</option>
                    </select>
                    <input type="number" id="keyDays" class="admin-input" placeholder="Дней действия" value="30" min="1">
                    <input type="number" id="keyCount" class="admin-input" placeholder="Количество ключей" value="1" min="1" max="20">
                    <button class="admin-action-btn" id="generateKeyBtn">Сгенерировать ключ(и)</button>
                </div>
                
                <div class="generated-keys" id="generatedKeys">
                    <!-- Сгенерированные ключи будут здесь -->
                </div>
                
                <button class="admin-action-btn" id="backFromGeneratorBtn" style="margin-top: 15px; background: linear-gradient(to right, #4CAF50, #45a049);">Вернуться в админ-панель</button>
            </div>
        </div>
    </div>

    <script>
        // Расширенная база данных с использованием localStorage
        const initializeDatabase = () => {
            if (!localStorage.getItem('dodepUsers')) {
                // Инициализация базы данных
                const defaultUsers = {
                    'RoftikDEV': {
                        key: '123123',
                        role: 'developer',
                        subscription: {
                            type: 'forever',
                            startDate: new Date(),
                            endDate: null, // Бессрочная подписка
                            price: 0
                        }
                    }
                };
                
                localStorage.setItem('dodepUsers', JSON.stringify(defaultUsers));
                localStorage.setItem('dodepActivationKeys', JSON.stringify({}));
                localStorage.setItem('dodepGeneratedKeys', JSON.stringify([]));
            }
        };

        // Получение данных из базы
        const getUsers = () => JSON.parse(localStorage.getItem('dodepUsers')) || {};
        const getActivationKeys = () => JSON.parse(localStorage.getItem('dodepActivationKeys')) || {};
        const getGeneratedKeys = () => JSON.parse(localStorage.getItem('dodepGeneratedKeys')) || [];

        // Сохранение данных в базу
        const saveUsers = (users) => localStorage.setItem('dodepUsers', JSON.stringify(users));
        const saveActivationKeys = (keys) => localStorage.setItem('dodepActivationKeys', JSON.stringify(keys));
        const saveGeneratedKeys = (keys) => localStorage.setItem('dodepGeneratedKeys', JSON.stringify(keys));

        // Иерархия ролей
        const roleHierarchy = {
            'user': 0,
            'helper': 1,
            'moder': 2,
            'admin': 3,
            'developer': 4
        };

        // Текущий пользователь
        let currentUser = null;

        document.addEventListener('DOMContentLoaded', function() {
            // Инициализация базы данных
            initializeDatabase();
            
            // Переключение между вкладками входа и регистрации
            document.getElementById('loginTab').addEventListener('click', function() {
                switchAuthTab('login');
            });
            
            document.getElementById('registerTab').addEventListener('click', function() {
                switchAuthTab('register');
            });
            
            // Обработчики входа и регистрации
            document.getElementById('loginBtn').addEventListener('click', login);
            document.getElementById('registerBtn').addEventListener('click', register);
            
            // Обработчики кнопок подписки
            document.getElementById('renewBtn').addEventListener('click', function() {
                alert('Функция продления подписки будет доступна в ближайшее время!');
            });
            
            document.getElementById('upgradeBtn').addEventListener('click', function() {
                alert('Доступные тарифы:\n\n- Базовый: 30 дней\n- Премиум: 60 дней\n- Про: 90 дней\n- Навсегда: Бессрочно');
            });
            
            document.getElementById('cancelBtn').addEventListener('click', function() {
                if(confirm('Вы уверены, что хотите отменить подписку?')) {
                    cancelSubscription();
                }
            });
            
            // Выход из системы
            document.getElementById('logoutBtn').addEventListener('click', logout);
            
            // Обработчики админ-панели
            document.getElementById('adminPanelBtn').addEventListener('click', showAdminPanel);
            document.getElementById('keyGeneratorBtn').addEventListener('click', showKeyGenerator);
            
            document.getElementById('backToUserBtn').addEventListener('click', hideAdminPanel);
            document.getElementById('backFromGeneratorBtn').addEventListener('click', function() {
                document.getElementById('keyGeneratorPanel').classList.add('hidden');
                document.getElementById('adminPanel').classList.remove('hidden');
            });
            
            // Обработчики вкладок админ-панели
            document.querySelectorAll('.admin-tab').forEach(tab => {
                tab.addEventListener('click', function() {
                    switchAdminTab(this.dataset.tab);
                });
            });
            
            // Обработчики действий в админ-панели
            document.getElementById('setRoleBtn').addEventListener('click', setUserRole);
            document.getElementById('deleteUserBtn').addEventListener('click', deleteUser);
            document.getElementById('applySubscriptionBtn').addEventListener('click', applyAdminAction);
            document.getElementById('generateKeyBtn').addEventListener('click', generateActivationKey);
            
            // Автовход по нажатию Enter
            document.getElementById('loginKey').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    login();
                }
            });
            
            document.getElementById('regKey').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    register();
                }
            });
        });
        
        function switchAuthTab(tab) {
            if (tab === 'login') {
                document.getElementById('loginTab').classList.add('active');
                document.getElementById('registerTab').classList.remove('active');
                document.getElementById('loginForm').classList.remove('hidden');
                document.getElementById('registerForm').classList.add('hidden');
            } else {
                document.getElementById('registerTab').classList.add('active');
                document.getElementById('loginTab').classList.remove('active');
                document.getElementById('registerForm').classList.remove('hidden');
                document.getElementById('loginForm').classList.add('hidden');
            }
        }
        
        function switchAdminTab(tab) {
            // Деактивируем все вкладки
            document.querySelectorAll('.admin-tab').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.admin-tab-content').forEach(c => c.classList.add('hidden'));
            
            // Активируем выбранную вкладку
            document.querySelector(`.admin-tab[data-tab="${tab}"]`).classList.add('active');
            document.getElementById(`${tab}Tab`).classList.remove('hidden');
            
            // Обновляем данные если необходимо
            if (tab === 'users') {
                updateUsersList();
            }
        }
        
        function login() {
            const username = document.getElementById('loginUsername').value;
            const key = document.getElementById('loginKey').value;
            
            if (!username || !key) {
                alert('Пожалуйста, введите логин и ключ');
                return;
            }
            
            const users = getUsers();
            
            // Проверка пользователя в базе
            if (users[username] && users[username].key === key) {
                currentUser = username;
                
                // Показываем лоадер
                document.getElementById('authSection').classList.add('hidden');
                document.getElementById('loaderSection').classList.remove('hidden');
                
                // Имитация загрузки данных
                setTimeout(function() {
                    document.getElementById('loaderSection').classList.add('hidden');
                    document.getElementById('subscriptionSection').classList.remove('hidden');
                    
                    // Обновление данных пользователя
                    updateUserData();
                    
                    // Показываем кнопки админ-панели для соответствующих ролей
                    const userRole = users[username].role;
                    if (userRole !== 'user') {
                        document.getElementById('adminPanelBtn').classList.remove('hidden');
                        document.getElementById('keyGeneratorBtn').classList.remove('hidden');
                        document.getElementById('subtitle').textContent = 'Панель управления';
                    }
                    
                    // Для хелперов и выше показываем генератор ключей
                    if (roleHierarchy[userRole] >= roleHierarchy.helper) {
                        document.getElementById('keyGeneratorBtn').classList.remove('hidden');
                    }
                }, 2000);
            } else {
                alert('Неверный логин или ключ');
            }
        }
        
        function register() {
            const username = document.getElementById('regUsername').value;
            const key = document.getElementById('regKey').value;
            
            if (!username || !key) {
                alert('Пожалуйста, заполните все поля');
                return;
            }
            
            const users = getUsers();
            const activationKeys = getActivationKeys();
            
            if (users[username]) {
                alert('Пользователь с таким логином уже существует');
                return;
            }
            
            // Проверка ключа активации
            if (!activationKeys[key] || activationKeys[key].used) {
                alert('Неверный или уже использованный ключ активации');
                return;
            }
            
            // Создание нового пользователя
            const keyData = activationKeys[key];
            const today = new Date();
            let endDate = null;
            
            if (keyData.type !== 'forever') {
                endDate = new Date(today);
                endDate.setDate(today.getDate() + keyData.days);
            }
            
            users[username] = {
                key: key, // Используем ключ как пароль
                role: 'user',
                subscription: {
                    type: keyData.type,
                    startDate: today,
                    endDate: endDate,
                    price: 0
                }
            };
            
            // Помечаем ключ как использованный
            activationKeys[key].used = true;
            
            // Сохраняем изменения
            saveUsers(users);
            saveActivationKeys(activationKeys);
            
            alert('Регистрация прошла успешно! Теперь вы можете войти в систему.');
            switchAuthTab('login');
            
            // Очищаем форму регистрации
            document.getElementById('regUsername').value = '';
            document.getElementById('regKey').value = '';
        }
        
        function logout() {
            currentUser = null;
            document.getElementById('subscriptionSection').classList.add('hidden');
            document.getElementById('authSection').classList.remove('hidden');
            document.getElementById('adminPanel').classList.add('hidden');
            document.getElementById('keyGeneratorPanel').classList.add('hidden');
            
            // Очищаем поля ввода
            document.getElementById('loginUsername').value = '';
            document.getElementById('loginKey').value = '';
        }
        
        function updateUserData() {
            const users = getUsers();
            const userData = users[currentUser];
            const subscription = userData.subscription;
            
            // Обновление аватара и имени
            document.getElementById('userAvatar').textContent = currentUser.charAt(0).toUpperCase();
            document.getElementById('userName').textContent = currentUser;
            
            // Обновление роли
            const roleNames = {
                'user': 'Пользователь',
                'helper': 'Хелпер',
                'moder': 'Модератор',
                'admin': 'Администратор',
                'developer': 'Разработчик'
            };
            
            document.getElementById('userRole').textContent = roleNames[userData.role];
            document.getElementById('userRole').className = `user-role role-${userData.role}`;
            
            if (subscription) {
                // Расчет оставшихся дней (если подписка не бессрочная)
                let daysLeft = '∞';
                let progress = 100;
                
                if (subscription.endDate) {
                    const today = new Date();
                    const endDate = new Date(subscription.endDate);
                    const timeDiff = endDate.getTime() - today.getTime();
                    daysLeft = Math.ceil(timeDiff / (1000 * 3600 * 24));
                    
                    // Расчет прогресса (для 30-дневной подписки)
                    const totalDays = 30;
                    progress = daysLeft > 0 ? Math.max(0, Math.min(100, 100 - (daysLeft / totalDays * 100))) : 100;
                }
                
                // Обновление интерфейса
                document.getElementById('statusDot').classList.remove('inactive');
                document.getElementById('statusDot').classList.add('active');
                document.getElementById('statusText').textContent = 'Активна';
                
                const typeNames = {
                    'basic': 'Базовый',
                    'premium': 'Премиум',
                    'pro': 'Про',
                    'forever': 'Навсегда'
                };
                
                document.getElementById('subscriptionType').textContent = typeNames[subscription.type] || 'Неизвестно';
                document.getElementById('subscriptionPrice').textContent = subscription.type === 'forever' ? 'Бесплатно' : (subscription.price + ' руб./мес');
                document.getElementById('endDate').textContent = subscription.type === 'forever' ? 'Никогда' : formatDate(subscription.endDate);
                document.getElementById('daysLeft').textContent = subscription.type === 'forever' ? '∞' : (daysLeft > 0 ? daysLeft + ' дней' : 'Истекла');
                
                document.getElementById('progressPercent').textContent = Math.round(progress) + '%';
                document.getElementById('progressBar').style.width = progress + '%';
            } else {
                // Нет активной подписки
                document.getElementById('statusDot').classList.remove('active');
                document.getElementById('statusDot').classList.add('inactive');
                document.getElementById('statusText').textContent = 'Неактивна';
                
                document.getElementById('subscriptionType').textContent = 'Отсутствует';
                document.getElementById('subscriptionPrice').textContent = '-';
                document.getElementById('endDate').textContent = '-';
                document.getElementById('daysLeft').textContent = '-';
                
                document.getElementById('progressPercent').textContent = '0%';
                document.getElementById('progressBar').style.width = '0%';
            }
        }
        
        function cancelSubscription() {
            const users = getUsers();
            
            if (users[currentUser].subscription) {
                users[currentUser].subscription = null;
                saveUsers(users);
                updateUserData();
                alert('Подписка отменена. Она будет активна до конца оплаченного периода.');
            } else {
                alert('У вас нет активной подписки для отмены.');
            }
        }
        
        function showAdminPanel() {
            document.getElementById('subscriptionSection').classList.add('hidden');
            document.getElementById('adminPanel').classList.remove('hidden');
            updateUsersList();
        }
        
        function hideAdminPanel() {
            document.getElementById('adminPanel').classList.add('hidden');
            document.getElementById('subscriptionSection').classList.remove('hidden');
        }
        
        function showKeyGenerator() {
            document.getElementById('subscriptionSection').classList.add('hidden');
            document.getElementById('keyGeneratorPanel').classList.remove('hidden');
            updateGeneratedKeysList();
        }
        
        function updateUsersList() {
            const usersList = document.getElementById('usersList');
            usersList.innerHTML = '';
            
            const users = getUsers();
            const currentUserData = users[currentUser];
            
            for (const username in users) {
                const user = users[username];
                
                // Проверка прав доступа (можно управлять только пользователями с меньшей ролью)
                if (roleHierarchy[user.role] >= roleHierarchy[currentUserData.role] && username !== currentUser) {
                    continue;
                }
                
                const userItem = document.createElement('div');
                userItem.className = 'user-item';
                
                const userInfo = document.createElement('div');
                userInfo.className = 'user-info-admin';
                
                const userName = document.createElement('div');
                userName.innerHTML = `<strong>${username}</strong> <span class="user-role role-${user.role}">${user.role}</span>`;
                
                const userSubscription = document.createElement('div');
                userSubscription.className = 'user-subscription';
                
                if (user.subscription) {
                    let subscriptionInfo = '';
                    
                    if (user.subscription.type === 'forever') {
                        subscriptionInfo = 'Навсегда';
                    } else {
                        const endDate = new Date(user.subscription.endDate);
                        const today = new Date();
                        const timeDiff = endDate.getTime() - today.getTime();
                        const daysLeft = Math.ceil(timeDiff / (1000 * 3600 * 24));
                        
                        subscriptionInfo = 
                            `${user.subscription.type} | До: ${formatDate(endDate)} | Осталось: ${daysLeft > 0 ? daysLeft + ' дней' : 'Истекла'}`;
                    }
                    
                    userSubscription.textContent = subscriptionInfo;
                } else {
                    userSubscription.textContent = 'Нет активной подписки';
                }
                
                userInfo.appendChild(userName);
                userInfo.appendChild(userSubscription);
                
                const userActions = document.createElement('div');
                userActions.className = 'user-actions';
                
                // Кнопки действий (только для пользователей с меньшей ролью)
                if (roleHierarchy[user.role] < roleHierarchy[currentUserData.role] || username === currentUser) {
                    const editBtn = document.createElement('button');
                    editBtn.className = 'small-btn';
                    editBtn.textContent = 'Изменить';
                    editBtn.onclick = function() {
                        document.getElementById('adminUsername').value = username;
                        document.getElementById('userRoleSelect').value = user.role;
                    };
                    
                    userActions.appendChild(editBtn);
                }
                
                userItem.appendChild(userInfo);
                userItem.appendChild(userActions);
                
                usersList.appendChild(userItem);
            }
        }
        
        function setUserRole() {
            const username = document.getElementById('adminUsername').value;
            const newRole = document.getElementById('userRoleSelect').value;
            
            if (!username) {
                alert('Введите логин пользователя');
                return;
            }
            
            const users = getUsers();
            const currentUserData = users[currentUser];
            
            if (!users[username]) {
                alert('Пользователь с таким логином не найден');
                return;
            }
            
            // Проверка прав доступа
            if (roleHierarchy[users[username].role] >= roleHierarchy[currentUserData.role] && username !== currentUser) {
                alert('Вы не можете изменить роль пользователя с равной или высшей ролью');
                return;
            }
            
            if (roleHierarchy[newRole] >= roleHierarchy[currentUserData.role] && username !== currentUser) {
                alert('Вы не можете назначить роль равную или выше вашей');
                return;
            }
            
            users[username].role = newRole;
            saveUsers(users);
            
            alert(`Роль пользователя ${username} успешно изменена на ${newRole}`);
            updateUsersList();
        }
        
        function deleteUser() {
            const username = document.getElementById('adminUsername').value;
            
            if (!username) {
                alert('Введите логин пользователя');
                return;
            }
            
            const users = getUsers();
            const currentUserData = users[currentUser];
            
            if (!users[username]) {
                alert('Пользователь с таким логином не найден');
                return;
            }
            
            if (username === currentUser) {
                alert('Вы не можете удалить свой собственный аккаунт');
                return;
            }
            
            // Проверка прав доступа
            if (roleHierarchy[users[username].role] >= roleHierarchy[currentUserData.role]) {
                alert('Вы не можете удалить пользователя с равной или высшей ролью');
                return;
            }
            
            if (confirm(`Вы уверены, что хотите удалить пользователя ${username}?`)) {
                delete users[username];
                saveUsers(users);
                alert(`Пользователь ${username} успешно удален`);
                updateUsersList();
            }
        }
        
        function applyAdminAction() {
            const username = document.getElementById('subUsername').value;
            const action = document.getElementById('subscriptionAction').value;
            const subscriptionType = document.getElementById('subscriptionTypeAdmin').value;
            const days = parseInt(document.getElementById('daysCount').value);
            
            if (!username) {
                alert('Введите логин пользователя');
                return;
            }
            
            const users = getUsers();
            const currentUserData = users[currentUser];
            
            if (!users[username]) {
                alert('Пользователь с таким логином не найден');
                return;
            }
            
            // Проверка прав доступа
            if (roleHierarchy[users[username].role] >= roleHierarchy[currentUserData.role] && username !== currentUser) {
                alert('Вы не можете управлять подпиской пользователя с равной или высшей ролью');
                return;
            }
            
            const today = new Date();
            
            switch (action) {
                case 'add':
                    let endDate = null;
                    
                    if (subscriptionType !== 'forever') {
                        endDate = new Date(today);
                        endDate.setDate(today.getDate() + days);
                    }
                    
                    users[username].subscription = {
                        type: subscriptionType,
                        startDate: today,
                        endDate: endDate,
                        price: 0
                    };
                    alert(`Подписка "${subscriptionType}" успешно выдана пользователю ${username}`);
                    break;
                    
                case 'remove':
                    users[username].subscription = null;
                    alert(`Подписка успешно удалена у пользователя ${username}`);
                    break;
                    
                case 'extend':
                    if (users[username].subscription) {
                        if (users[username].subscription.type === 'forever') {
                            alert('Нельзя продлить бессрочную подписку');
                            return;
                        }
                        
                        const currentEndDate = new Date(users[username].subscription.endDate);
                        const newEndDate = new Date(currentEndDate);
                        newEndDate.setDate(currentEndDate.getDate() + days);
                        users[username].subscription.endDate = newEndDate;
                        alert(`Подписка успешно продлена на ${days} дней для пользователя ${username}`);
                    } else {
                        alert('У пользователя нет активной подписки для продления');
                    }
                    break;
            }
            
            saveUsers(users);
            
            // Если действие применяется к текущему пользователю, обновляем его данные
            if (username === currentUser) {
                updateUserData();
            }
        }
        
        function generateActivationKey() {
            const type = document.getElementById('keyType').value;
            const days = type === 'forever' ? 0 : parseInt(document.getElementById('keyDays').value);
            const count = parseInt(document.getElementById('keyCount').value);
            
            if (type !== 'forever' && (days <= 0 || days > 365)) {
                alert('Срок действия должен быть от 1 до 365 дней');
                return;
            }
            
            if (count <= 0 || count > 20) {
                alert('Количество ключей должно быть от 1 до 20');
                return;
            }
            
            const activationKeys = getActivationKeys();
            const generatedKeys = getGeneratedKeys();
            
            for (let i = 0; i < count; i++) {
                // Генерация уникального ключа
                const key = 'DODEP-' + 
                    Math.random().toString(36).substring(2, 6).toUpperCase() + '-' +
                    Math.random().toString(36).substring(2, 6).toUpperCase() + '-' +
                    Math.random().toString(36).substring(2, 6).toUpperCase();
                
                // Сохраняем ключ в базу
                activationKeys[key] = {
                    type: type,
                    days: days,
                    used: false,
                    generatedBy: currentUser,
                    generatedAt: new Date()
                };
                
                // Добавляем ключ в историю
                generatedKeys.push({
                    key: key,
                    type: type,
                    days: days,
                    generatedBy: currentUser,
                    generatedAt: new Date()
                });
            }
            
            // Сохраняем изменения
            saveActivationKeys(activationKeys);
            saveGeneratedKeys(generatedKeys);
            
            alert(`Успешно сгенерировано ${count} ключей!`);
            updateGeneratedKeysList();
        }
        
        function updateGeneratedKeysList() {
            const keysList = document.getElementById('generatedKeys');
            keysList.innerHTML = '';
            
            const generatedKeys = getGeneratedKeys();
            
            if (generatedKeys.length === 0) {
                keysList.innerHTML = '<p style="text-align: center; color: #aaa;">Нет сгенерированных ключей</p>';
                return;
            }
            
            // Сортируем ключи по дате (новые сверху)
            const sortedKeys = [...generatedKeys].sort((a, b) => new Date(b.generatedAt) - new Date(a.generatedAt));
            
            sortedKeys.forEach(keyData => {
                const keyItem = document.createElement('div');
                keyItem.className = 'key-item-admin';
                
                const keyDetails = document.createElement('div');
                keyDetails.innerHTML = `
                    <strong>${keyData.key}</strong><br>
                    <small>Тип: ${keyData.type} | Дней: ${keyData.days || '∞'} | Сгенерирован: ${formatDate(new Date(keyData.generatedAt))}</small>
                `;
                
                const keyActions = document.createElement('div');
                keyActions.className = 'user-actions';
                
                const copyBtn = document.createElement('button');
                copyBtn.className = 'small-btn';
                copyBtn.textContent = 'Копировать';
                copyBtn.onclick = function() {
                    navigator.clipboard.writeText(keyData.key).then(function() {
                        copyBtn.textContent = 'Скопировано!';
                        setTimeout(() => copyBtn.textContent = 'Копировать', 2000);
                    });
                };
                
                keyActions.appendChild(copyBtn);
                keyItem.appendChild(keyDetails);
                keyItem.appendChild(keyActions);
                
                keysList.appendChild(keyItem);
            });
        }
        
        function formatDate(date) {
            const day = String(date.getDate()).padStart(2, '0');
            const month = String(date.getMonth() + 1).padStart(2, '0');
            const year = date.getFullYear();
            return `${day}.${month}.${year}`;
        }
    </script>
</body>
</html>
