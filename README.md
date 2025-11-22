<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Моя поисковая система</title>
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
            color: #333;
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        header {
            text-align: center;
            padding: 40px 0;
            color: white;
        }
        
        h1 {
            font-size: 3rem;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }
        
        .tagline {
            font-size: 1.2rem;
            opacity: 0.9;
            margin-bottom: 30px;
        }
        
        .search-container {
            background: white;
            border-radius: 50px;
            padding: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            max-width: 700px;
            margin: 0 auto 40px;
            display: flex;
            transition: all 0.3s ease;
        }
        
        .search-container:focus-within {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.3);
        }
        
        #search-input {
            flex: 1;
            border: none;
            outline: none;
            padding: 15px 20px;
            font-size: 1.1rem;
            border-radius: 50px;
        }
        
        #search-button {
            background: #4285f4;
            color: white;
            border: none;
            border-radius: 50px;
            padding: 15px 30px;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        #search-button:hover {
            background: #3367d6;
            transform: scale(1.05);
        }
        
        .results-container {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
            display: none;
        }
        
        .result-item {
            margin-bottom: 25px;
            padding-bottom: 25px;
            border-bottom: 1px solid #eee;
        }
        
        .result-item:last-child {
            border-bottom: none;
            margin-bottom: 0;
            padding-bottom: 0;
        }
        
        .result-title {
            font-size: 1.3rem;
            color: #1a0dab;
            text-decoration: none;
            margin-bottom: 8px;
            display: block;
        }
        
        .result-title:hover {
            text-decoration: underline;
        }
        
        .result-url {
            color: #006621;
            font-size: 0.9rem;
            margin-bottom: 8px;
        }
        
        .result-snippet {
            color: #545454;
            line-height: 1.5;
        }
        
        .stats {
            color: #70757a;
            margin-bottom: 20px;
            font-size: 0.9rem;
        }
        
        .logo {
            font-size: 2.5rem;
            margin-bottom: 10px;
            color: white;
        }
        
        .footer {
            text-align: center;
            margin-top: 40px;
            color: rgba(255, 255, 255, 0.7);
            font-size: 0.9rem;
        }
        
        .quick-searches {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        .quick-search {
            background: rgba(255, 255, 255, 0.2);
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .quick-search:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: translateY(-3px);
        }
        
        .loading {
            text-align: center;
            padding: 30px;
            display: none;
        }
        
        .spinner {
            border: 5px solid rgba(255, 255, 255, 0.3);
            border-radius: 50%;
            border-top: 5px solid white;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        @media (max-width: 768px) {
            h1 {
                font-size: 2.2rem;
            }
            
            .search-container {
                flex-direction: column;
                border-radius: 20px;
            }
            
            #search-input {
                border-radius: 20px;
                margin-bottom: 10px;
            }
            
            #search-button {
                border-radius: 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <div class="logo">
                <i class="fas fa-search"></i>
            </div>
            <h1>БулаПоиск</h1>
            <p class="tagline">Найдите всё, что вам нужно</p>
            
            <div class="search-container">
                <input type="text" id="search-input" placeholder="Введите ваш запрос...">
                <button id="search-button">
                    <i class="fas fa-search"></i> Поиск
                </button>
            </div>
            
            <div class="quick-searches">
                <button class="quick-search" data-query="новости технологий">Новости технологий</button>
                <button class="quick-search" data-query="рецепты выпечки">Рецепты выпечки</button>
                <button class="quick-search" data-query="путешествия по России">Путешествия по России</button>
                <button class="quick-search" data-query="онлайн обучение">Онлайн обучение</button>
            </div>
        </header>
        
        <div class="loading" id="loading">
            <div class="spinner"></div>
            <p>Ищем результаты для вашего запроса...</p>
        </div>
        
        <div class="results-container" id="results-container">
            <div class="stats" id="stats"></div>
            <div id="results-list"></div>
        </div>
        
        <div class="footer">
            <p>МойПоиск &copy; 2023 | Простая и эффективная поисковая система</p>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const searchInput = document.getElementById('search-input');
            const searchButton = document.getElementById('search-button');
            const resultsContainer = document.getElementById('results-container');
            const resultsList = document.getElementById('results-list');
            const stats = document.getElementById('stats');
            const loading = document.getElementById('loading');
            const quickSearches = document.querySelectorAll('.quick-search');
            
            // Функция для выполнения поиска
            function performSearch(query) {
                if (!query.trim()) return;
                
                // Показать индикатор загрузки
                loading.style.display = 'block';
                resultsContainer.style.display = 'none';
                
                // В реальном приложении здесь был бы запрос к API поисковой системы
                // Для демонстрации мы используем имитацию поиска
                setTimeout(() => {
                    // Скрыть индикатор загрузки
                    loading.style.display = 'none';
                    
                    // Показать контейнер с результатами
                    resultsContainer.style.display = 'block';
                    
                    // Очистить предыдущие результаты
                    resultsList.innerHTML = '';
                    
                    // Обновить статистику
                    stats.textContent = `Результаты поиска для "${query}" (примерно 12 500 000 результатов)`;
                    
                    // Добавить результаты поиска
                    const results = generateMockResults(query);
                    
                    results.forEach(result => {
                        const resultItem = document.createElement('div');
                        resultItem.className = 'result-item';
                        
                        resultItem.innerHTML = `
                            <a href="#" class="result-title">${result.title}</a>
                            <div class="result-url">${result.url}</div>
                            <div class="result-snippet">${result.snippet}</div>
                        `;
                        
                        resultsList.appendChild(resultItem);
                    });
                }, 1500);
            }
            
            // Генерация примеров результатов для демонстрации
            function generateMockResults(query) {
                const baseResults = [
                    {
                        title: `Лучшие статьи о "${query}" - Полное руководство`,
                        url: `https://example.com/guide/${query.replace(/\s+/g, '-')}`,
                        snippet: `Исчерпывающее руководство по теме "${query}". Узнайте все, что вам нужно знать, от основ до продвинутых техник. Включает примеры, советы и рекомендации экспертов.`
                    },
                    {
                        title: `${query} - Википедия`,
                        url: `https://wikipedia.org/wiki/${query.replace(/\s+/g, '_')}`,
                        snippet: `Свободная энциклопедия о "${query}". История, основные понятия, применение и современное состояние. Статья регулярно обновляется сообществом.`
                    },
                    {
                        title: `Как освоить "${query}" за 30 дней`,
                        url: `https://learnfast.com/tutorial/${query.replace(/\s+/g, '-')}`,
                        snippet: `Пошаговый план обучения "${query}" с нуля до продвинутого уровня. Практические задания, видеоуроки и тесты для проверки знаний. Начните сегодня!`
                    },
                    {
                        title: `Новости и тренды в области "${query}"`,
                        url: `https://newsportal.com/category/${query.replace(/\s+/g, '-')}`,
                        snippet: `Последние новости, исследования и инновации в сфере "${query}". Аналитика от ведущих экспертов, интервью и прогнозы на будущее.`
                    },
                    {
                        title: `${query} - Курсы и обучение онлайн`,
                        url: `https://online-courses.com/subject/${query.replace(/\s+/g, '-')}`,
                        snippet: `Лучшие онлайн-курсы по теме "${query}" от ведущих университетов и компаний. Бесплатные и платные варианты с сертификатами. Начните карьеру в этой области!`
                    }
                ];
                
                return baseResults;
            }
            
            // Обработчик клика по кнопке поиска
            searchButton.addEventListener('click', function() {
                performSearch(searchInput.value);
            });
            
            // Обработчик нажатия Enter в поле ввода
            searchInput.addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    performSearch(searchInput.value);
                }
            });
            
            // Обработчики для быстрого поиска
            quickSearches.forEach(button => {
                button.addEventListener('click', function() {
                    const query = this.getAttribute('data-query');
                    searchInput.value = query;
                    performSearch(query);
                });
            });
            
            // Фокус на поле ввода при загрузке страницы
            searchInput.focus();
        });
    </script>
</body>
</html>
