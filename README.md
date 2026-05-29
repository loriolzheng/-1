# -1
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>英语学习网站 - 与小动物一起学英语</title>
    <!-- Tailwind CSS v3 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome -->
    <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#4F46E5',
                        secondary: '#EC4899',
                        accent: '#10B981',
                        neutral: '#F3F4F6',
                        'neutral-dark': '#6B7280',
                    },
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                    },
                    animation: {
                        'bounce-slow': 'bounce 2s infinite',
                        'wiggle': 'wiggle 1s ease-in-out infinite',
                    },
                    keyframes: {
                        wiggle: {
                            '0%, 100%': { transform: 'rotate(-3deg)' },
                            '50%': { transform: 'rotate(3deg)' },
                        }
                    }
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .text-shadow {
                text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
            }
            .transition-all-300 {
                transition: all 300ms ease-in-out;
            }
            .animal-card {
                @apply bg-white rounded-2xl shadow-lg p-4 cursor-pointer transform transition-all hover:scale-105 hover:shadow-xl;
            }
            .btn-primary {
                @apply bg-primary text-white px-6 py-3 rounded-lg font-semibold hover:bg-opacity-90 transition-all shadow-md;
            }
            .btn-secondary {
                @apply bg-secondary text-white px-6 py-3 rounded-lg font-semibold hover:bg-opacity-90 transition-all shadow-md;
            }
            .btn-accent {
                @apply bg-accent text-white px-6 py-3 rounded-lg font-semibold hover:bg-opacity-90 transition-all shadow-md;
            }
            .input-primary {
                @apply border-2 border-gray-300 rounded-lg px-4 py-3 focus:outline-none focus:border-primary transition-all;
            }
            .card {
                @apply bg-white rounded-2xl shadow-lg p-6;
            }
        }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-purple-50 min-h-screen">
    <div id="app" class="container mx-auto px-4 py-8">
        <!-- 欢迎页面 -->
        <div id="welcome-screen" class="flex flex-col items-center justify-center min-h-[80vh]">
            <h1 class="text-5xl md:text-6xl font-bold text-center mb-8 text-primary text-shadow">
                与小动物一起学英语
            </h1>
            <p class="text-xl text-center mb-12 max-w-2xl text-neutral-dark">
                选择你喜欢的小动物伙伴，开始你的英语学习之旅吧！
            </p>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 w-full max-w-5xl">
                <!-- 猫 -->
                <div class="animal-card" data-animal="cat">
                    <img src="https://p11-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/1686b166e6c046acbb09e90843dcbddf~tplv-a9rns2rl98-image.image?lk3s=8e244e95&rcl=202604082144195267D366128EDE0FC5A1&rrcfp=f06b921b&x-expires=1778247882&x-signature=vBoICUN7ybD456lDpyADIhfPy1E%3D" 
                         alt="猫" class="w-full h-48 object-contain mb-4">
                    <h3 class="text-xl font-bold text-center text-primary">语语</h3>
                </div>
                
                <!-- 狗 -->
                <div class="animal-card" data-animal="dog">
                    <img src="https://p11-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/78e1e263807b4060891ef3c24f4f3955~tplv-a9rns2rl98-image.image?lk3s=8e244e95&rcl=202604082144195267D366128EDE0FC5A1&rrcfp=f06b921b&x-expires=1778247882&x-signature=rKjHHxHRAD51w9cqBX8M5dRbnU8%3D" 
                         alt="狗" class="w-full h-48 object-contain mb-4">
                    <h3 class="text-xl font-bold text-center text-primary">旺旺</h3>
                </div>
                
                <!-- 兔子 -->
                <div class="animal-card" data-animal="rabbit">
                    <img src="https://p6-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/a62a49f6497848e78ffcaced9c2ea5d6~tplv-a9rns2rl98-image.image?lk3s=8e244e95&rcl=202604082144195267D366128EDE0FC5A1&rrcfp=f06b921b&x-expires=1778247882&x-signature=srhf%2FAtdcjOvgXaq5AcUIVJTi3E%3D" 
                         alt="兔子" class="w-full h-48 object-contain mb-4">
                    <h3 class="text-xl font-bold text-center text-primary">跳跳</h3>
                </div>
                
                <!-- 熊猫 -->
                <div class="animal-card" data-animal="panda">
                    <img src="https://p26-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/30d09d3445244ef796892a67a4014469~tplv-a9rns2rl98-image.image?lk3s=8e244e95&rcl=202604082144195267D366128EDE0FC5A1&rrcfp=f06b921b&x-expires=1778247886&x-signature=pEUZ7vHOAlF1FK3Wj%2FuKOl98l2M%3D" 
                         alt="熊猫" class="w-full h-48 object-contain mb-4">
                    <h3 class="text-xl font-bold text-center text-primary">盼盼</h3>
                </div>
            </div>
        </div>

        <!-- 主学习界面 -->
        <div id="learning-screen" class="hidden">
            <div class="flex justify-between items-center mb-8">
                <button id="back-btn" class="flex items-center text-primary font-semibold">
                    <i class="fa fa-arrow-left mr-2"></i> 返回选择
                </button>
                <h2 class="text-2xl font-bold text-primary">英语学习</h2>
                <div class="w-20"></div> <!-- 占位，保持标题居中 -->
            </div>

            <div class="flex flex-col lg:flex-row gap-8">
                <!-- 左侧：动物伙伴 -->
                <div class="lg:w-1/3 flex flex-col items-center">
                    <div id="selected-animal" class="w-64 h-64 mb-6 animate-bounce-slow">
                        <!-- 选中的动物图片将在这里显示 -->
                    </div>
                    <div id="animal-speech-bubble" class="bg-white rounded-2xl p-4 shadow-lg mb-6 max-w-xs text-center">
                        你好！我是你的英语学习伙伴。请输入一个单词开始学习吧！
                    </div>
                    <button id="listen-btn" class="btn-primary flex items-center">
                        <i class="fa fa-volume-up mr-2"></i> 听发音
                    </button>
                </div>

                <!-- 右侧：功能区域 -->
                <div class="lg:w-2/3">
                    <!-- 单词学习 -->
                    <div class="card mb-8">
                        <h3 class="text-xl font-bold mb-4 text-primary">单词学习</h3>
                        <div class="flex gap-4 mb-6">
                            <input id="word-input" type="text" class="input-primary flex-grow" placeholder="输入英语或中文单词...">
                            <button id="search-btn" class="btn-primary">
                                <i class="fa fa-search mr-2"></i> 查询
                            </button>
                        </div>
                        <div id="word-result" class="hidden">
                            <div class="flex justify-between items-center mb-4">
                                <h4 id="word-title" class="text-2xl font-bold text-primary"></h4>
                                <button id="play-pronunciation" class="text-accent hover:text-accent/80 transition-all">
                                    <i class="fa fa-volume-up text-2xl"></i>
                                </button>
                            </div>
                            <p id="word-phonetic" class="text-neutral-dark mb-4"></p>
                            <div id="word-meanings" class="space-y-4"></div>
                        </div>
                    </div>

                    <!-- 发音练习 -->
                    <div class="card mb-8">
                        <h3 class="text-xl font-bold mb-4 text-primary">发音练习</h3>
                        <p class="mb-4 text-neutral-dark">练习朗读单词，获得发音评分</p>
                        <div class="flex gap-4">
                            <button id="start-recording" class="btn-secondary flex items-center">
                                <i class="fa fa-microphone mr-2"></i> 开始录音
                            </button>
                            <button id="stop-recording" class="btn-secondary flex items-center hidden">
                                <i class="fa fa-stop mr-2"></i> 停止录音
                            </button>
                        </div>
                        <div id="recording-status" class="mt-4 hidden">
                            <div class="flex items-center">
                                <div class="w-4 h-4 bg-red-500 rounded-full animate-pulse mr-2"></div>
                                <span>正在录音...</span>
                            </div>
                        </div>
                        <div id="pronunciation-result" class="mt-4 hidden">
                            <h4 class="font-semibold mb-2">发音评分：<span id="pronunciation-score" class="text-accent"></span></h4>
                            <div class="w-full bg-gray-200 rounded-full h-2.5">
                                <div id="score-bar" class="bg-accent h-2.5 rounded-full" style="width: 0%"></div>
                            </div>
                            <p id="pronunciation-feedback" class="mt-2 text-sm"></p>
                        </div>
                    </div>

                    <!-- 听写练习 -->
                    <div class="card">
                        <h3 class="text-xl font-bold mb-4 text-primary">听写练习</h3>
                        <p class="mb-4 text-neutral-dark">选择单词数量，开始听写练习</p>
                        <div class="flex flex-wrap gap-4 mb-6">
                            <button class="dictation-btn px-4 py-2 border-2 border-primary text-primary rounded-lg hover:bg-primary hover:text-white transition-all" data-count="10">10个单词</button>
                            <button class="dictation-btn px-4 py-2 border-2 border-primary text-primary rounded-lg hover:bg-primary hover:text-white transition-all" data-count="15">15个单词</button>
                            <button class="dictation-btn px-4 py-2 border-2 border-primary text-primary rounded-lg hover:bg-primary hover:text-white transition-all" data-count="20">20个单词</button>
                            <button class="dictation-btn px-4 py-2 border-2 border-primary text-primary rounded-lg hover:bg-primary hover:text-white transition-all" data-count="30">30个单词</button>
                        </div>
                        <div id="dictation-area" class="hidden">
                            <div class="flex justify-between items-center mb-4">
                                <h4 class="font-semibold">当前进度：<span id="dictation-progress">0/0</span></h4>
                                <button id="play-dictation-word" class="text-accent hover:text-accent/80 transition-all">
                                    <i class="fa fa-volume-up text-2xl"></i>
                                </button>
                            </div>
                            <input id="dictation-input" type="text" class="input-primary w-full mb-4" placeholder="请输入你听到的单词...">
                            <div class="flex gap-4">
                                <button id="check-dictation" class="btn-accent">检查答案</button>
                                <button id="next-dictation" class="btn-primary hidden">下一个</button>
                            </div>
                            <div id="dictation-result" class="mt-4 hidden">
                                <div id="dictation-correct" class="hidden">
                                    <p class="text-accent font-semibold"><i class="fa fa-check-circle mr-2"></i> 正确！</p>
                                </div>
                                <div id="dictation-wrong" class="hidden">
                                    <p class="text-red-500 font-semibold"><i class="fa fa-times-circle mr-2"></i> 错误</p>
                                    <p>正确答案：<span id="dictation-correct-answer" class="font-semibold"></span></p>
                                </div>
                            </div>
                            <div id="dictation-summary" class="mt-6 hidden">
                                <h4 class="font-bold text-lg mb-2">练习完成！</h4>
                                <p>正确率：<span id="dictation-accuracy" class="font-semibold text-primary"></span></p>
                                <button id="restart-dictation" class="btn-primary mt-4">重新开始</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // 动物数据
        const animals = {
            cat: {
                name: "语语",
                image: "https://p11-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/1686b166e6c046acbb09e90843dcbddf~tplv-a9rns2rl98-image.image?lk3s=8e244e95&rcl=202604082144195267D366128EDE0FC5A1&rrcfp=f06b921b&x-expires=1778247882&x-signature=vBoICUN7ybD456lDpyADIhfPy1E%3D",
                greetings: [
                    "你好！我是语语，很高兴成为你的英语学习伙伴！",
                    "让我们一起学习英语吧！",
                    "输入一个单词，开始我们的学习之旅！"
                ]
            },
            dog: {
                name: "旺旺",
                image: "https://p11-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/78e1e263807b4060891ef3c24f4f3955~tplv-a9rns2rl98-image.image?lk3s=8e244e95&rcl=202604082144195267D366128EDE0FC5A1&rrcfp=f06b921b&x-expires=1778247882&x-signature=rKjHHxHRAD51w9cqBX8M5dRbnU8%3D",
                greetings: [
                    "汪汪！我是旺旺，你的英语学习伙伴！",
                    "准备好学习英语了吗？",
                    "输入单词，我们一起学习吧！"
                ]
            },
            rabbit: {
                name: "跳跳",
                image: "https://p6-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/a62a49f6497848e78ffcaced9c2ea5d6~tplv-a9rns2rl98-image.image?lk3s=8e244e95&rcl=202604082144195267D366128EDE0FC5A1&rrcfp=f06b921b&x-expires=1778247882&x-signature=srhf%2FAtdcjOvgXaq5AcUIVJTi3E%3D",
                greetings: [
                    "大家好！我是跳跳，很高兴认识你！",
                    "让我们一起快乐学习英语吧！",
                    "输入单词开始学习吧！"
                ]
            },
            panda: {
                name: "盼盼",
                image: "https://p26-flow-imagex-sign.byteimg.com/tos-cn-i-a9rns2rl98/rc/pc/super_tool/30d09d3445244ef796892a67a4014469~tplv-a9rns2rl98-image.image?lk3s=8e244e95&rcl=202604082144195267D366128EDE0FC5A1&rrcfp=f06b921b&x-expires=1778247886&x-signature=pEUZ7vHOAlF1FK3Wj%2FuKOl98l2M%3D",
                greetings: [
                    "你好！我是盼盼，你的英语学习伙伴！",
                    "让我们一起学习英语吧！",
                    "输入单词，开始学习！"
                ]
            }
        };

        // 英语单词数据库（示例数据）
        const englishWords = [
            "hello", "world", "apple", "banana", "computer", "phone", "book", "pen", "paper", "desk",
            "chair", "table", "window", "door", "room", "house", "car", "bus", "train", "plane",
            "bird", "cat", "dog", "fish", "water", "food", "milk", "coffee", "tea", "juice",
            "red", "blue", "green", "yellow", "black", "white", "big", "small", "tall", "short",
            "happy", "sad", "angry", "excited", "tired", "hungry", "thirsty", "hot", "cold", "warm",
            "father", "mother", "brother", "sister", "friend", "teacher", "student", "doctor", "nurse", "police",
            "one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten",
            "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen", "twenty",
            "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday",
            "January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"
        ];

        // 当前状态
        let currentState = {
            selectedAnimal: null,
            currentWord: null,
            recording: false,
            recognition: null,
            dictationWords: [],
            currentDictationIndex: 0,
            dictationCorrectCount: 0
        };

        // DOM 元素
        const welcomeScreen = document.getElementById('welcome-screen');
        const learningScreen = document.getElementById('learning-screen');
        const animalCards = document.querySelectorAll('.animal-card');
        const backBtn = document.getElementById('back-btn');
        const selectedAnimal = document.getElementById('selected-animal');
        const animalSpeechBubble = document.getElementById('animal-speech-bubble');
        const wordInput = document.getElementById('word-input');
        const searchBtn = document.getElementById('search-btn');
        const wordResult = document.getElementById('word-result');
        const wordTitle = document.getElementById('word-title');
        const wordPhonetic = document.getElementById('word-phonetic');
        const wordMeanings = document.getElementById('word-meanings');
        const playPronunciation = document.getElementById('play-pronunciation');
        const startRecording = document.getElementById('start-recording');
        const stopRecording = document.getElementById('stop-recording');
        const recordingStatus = document.getElementById('recording-status');
        const pronunciationResult = document.getElementById('pronunciation-result');
        const pronunciationScore = document.getElementById('pronunciation-score');
        const scoreBar = document.getElementById('score-bar');
        const pronunciationFeedback = document.getElementById('pronunciation-feedback');
        const dictationBtns = document.querySelectorAll('.dictation-btn');
        const dictationArea = document.getElementById('dictation-area');
        const dictationProgress = document.getElementById('dictation-progress');
        const playDictationWord = document.getElementById('play-dictation-word');
        const dictationInput = document.getElementById('dictation-input');
        const checkDictation = document.getElementById('check-dictation');
        const nextDictation = document.getElementById('next-dictation');
        const dictationResult = document.getElementById('dictation-result');
        const dictationCorrect = document.getElementById('dictation-correct');
        const dictationWrong = document.getElementById('dictation-wrong');
        const dictationCorrectAnswer = document.getElementById('dictation-correct-answer');
        const dictationSummary = document.getElementById('dictation-summary');
        const dictationAccuracy = document.getElementById('dictation-accuracy');
        const restartDictation = document.getElementById('restart-dictation');
        const listenBtn = document.getElementById('listen-btn');

        // 初始化
        function init() {
            // 动物卡片点击事件
            animalCards.forEach(card => {
                card.addEventListener('click', () => {
                    const animalType = card.dataset.animal;
                    selectAnimal(animalType);
                });
            });

            // 返回按钮点击事件
            backBtn.addEventListener('click', () => {
                showWelcomeScreen();
            });

            // 搜索按钮点击事件
            searchBtn.addEventListener('click', () => {
                const word = wordInput.value.trim();
                if (word) {
                    searchWord(word);
                }
            });

            // 回车键搜索
            wordInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    const word = wordInput.value.trim();
                    if (word) {
                        searchWord(word);
                    }
                }
            });

            // 播放发音按钮点击事件
            playPronunciation.addEventListener('click', () => {
                if (currentState.currentWord) {
                    playWordPronunciation(currentState.currentWord);
                }
            });

            // 开始录音按钮点击事件
            startRecording.addEventListener('click', () => {
                if (currentState.currentWord) {
                    startPronunciationRecording();
                } else {
                    showAnimalMessage("请先查询一个单词再进行发音练习！");
                }
            });

            // 停止录音按钮点击事件
            stopRecording.addEventListener('click', () => {
                stopPronunciationRecording();
            });

            // 听写按钮点击事件
            dictationBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    const count = parseInt(btn.dataset.count);
                    startDictation(count);
                });
            });

            // 播放听写单词按钮点击事件
            playDictationWord.addEventListener('click', () => {
                if (currentState.dictationWords.length > 0 && currentState.currentDictationIndex < currentState.dictationWords.length) {
                    const word = currentState.dictationWords[currentState.currentDictationIndex];
                    speakText(word);
                }
            });

            // 检查听写答案按钮点击事件
            checkDictation.addEventListener('click', () => {
                checkDictationAnswer();
            });

            // 下一个听写单词按钮点击事件
            nextDictation.addEventListener('click', () => {
                nextDictationWord();
            });

            // 重新开始听写按钮点击事件
            restartDictation.addEventListener('click', () => {
                const count = currentState.dictationWords.length;
                startDictation(count);
            });

            // 听动物说话按钮点击事件
            listenBtn.addEventListener('click', () => {
                if (animalSpeechBubble.textContent) {
                    speakText(animalSpeechBubble.textContent);
                }
            });

            // 初始化语音识别
            initSpeechRecognition();
        }

        // 选择动物
        function selectAnimal(animalType) {
            currentState.selectedAnimal = animalType;
            const animal = animals[animalType];
            
            // 设置选中的动物图片
            selectedAnimal.innerHTML = `<img src="${animal.image}" alt="${animal.name}" class="w-full h-full object-contain">`;
            
            // 显示随机问候语
            const randomGreeting = animal.greetings[Math.floor(Math.random() * animal.greetings.length)];
            showAnimalMessage(randomGreeting);
            
            // 显示学习界面
            showLearningScreen();
        }

        // 显示欢迎界面
        function showWelcomeScreen() {
            welcomeScreen.classList.remove('hidden');
            learningScreen.classList.add('hidden');
            currentState.selectedAnimal = null;
            currentState.currentWord = null;
            resetWordResult();
            resetPronunciationResult();
            resetDictationArea();
        }

        // 显示学习界面
        function showLearningScreen() {
            welcomeScreen.classList.add('hidden');
            learningScreen.classList.remove('hidden');
        }

        // 显示动物消息
        function showAnimalMessage(message) {
            animalSpeechBubble.textContent = message;
            // 可以选择是否自动播放动物说话
            // speakText(message);
        }

        // 搜索单词
        async function searchWord(word) {
            try {
                // 使用 Free Dictionary API 查询单词
                const response = await fetch(`https://api.dictionaryapi.dev/api/v2/entries/en/${encodeURIComponent(word)}`);
                
                if (!response.ok) {
                    throw new Error('Word not found');
                }
                
                const data = await response.json();
                displayWordResult(data[0]);
                currentState.currentWord = data[0];
                
                // 显示动物消息
                const animal = animals[currentState.selectedAnimal];
                const messages = [
                    `让我们来学习"${word}"这个单词吧！`,
                    `"${word}"是一个很好的单词，让我们一起学习！`,
                    `你想了解"${word}"的什么呢？发音还是意思？`
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
                
            } catch (error) {
                console.error('Error searching word:', error);
                showAnimalMessage(`抱歉，我找不到"${word}"这个单词。请尝试其他单词！`);
                resetWordResult();
                currentState.currentWord = null;
            }
        }

        // 显示单词结果
        function displayWordResult(wordData) {
            wordTitle.textContent = wordData.word;
            
            // 设置音标
            if (wordData.phonetic) {
                wordPhonetic.textContent = wordData.phonetic;
                wordPhonetic.classList.remove('hidden');
            } else {
                wordPhonetic.classList.add('hidden');
            }
            
            // 设置词义
            wordMeanings.innerHTML = '';
            wordData.meanings.forEach(meaning => {
                const partOfSpeech = document.createElement('div');
                partOfSpeech.className = 'mb-2';
                partOfSpeech.innerHTML = `<h5 class="font-semibold text-primary">${meaning.partOfSpeech}</h5>`;
                
                const definitionsList = document.createElement('ul');
                definitionsList.className = 'list-disc pl-5 space-y-1';
                
                meaning.definitions.forEach(def => {
                    const li = document.createElement('li');
                    li.textContent = def.definition;
                    
                    if (def.example) {
                        const exampleSpan = document.createElement('span');
                        exampleSpan.className = 'text-neutral-dark text-sm block mt-1';
                        exampleSpan.textContent = `例：${def.example}`;
                        li.appendChild(exampleSpan);
                    }
                    
                    definitionsList.appendChild(li);
                });
                
                partOfSpeech.appendChild(definitionsList);
                wordMeanings.appendChild(partOfSpeech);
            });
            
            wordResult.classList.remove('hidden');
        }

        // 重置单词结果
        function resetWordResult() {
            wordResult.classList.add('hidden');
            wordTitle.textContent = '';
            wordPhonetic.textContent = '';
            wordMeanings.innerHTML = '';
        }

        // 播放单词发音
        function playWordPronunciation(wordData) {
            // 尝试找到音频URL
            if (wordData.phonetics && wordData.phonetics.length > 0) {
                const audioUrl = wordData.phonetics.find(p => p.audio && p.audio.trim() !== '')?.audio;
                
                if (audioUrl) {
                    const audio = new Audio(audioUrl);
                    audio.play().catch(error => {
                        console.error('Error playing audio:', error);
                        // 如果音频播放失败，使用文字转语音
                        speakText(wordData.word);
                    });
                } else {
                    // 如果没有音频URL，使用文字转语音
                    speakText(wordData.word);
                }
            } else {
                // 使用文字转语音
                speakText(wordData.word);
            }
        }

        // 文字转语音
        function speakText(text) {
            if ('speechSynthesis' in window) {
                // 创建语音实例
                const utterance = new SpeechSynthesisUtterance(text);
                
                // 设置语音属性
                utterance.lang = 'en-US'; // 英语发音
                utterance.rate = 0.9; // 语速稍慢
                utterance.pitch = 1; // 音高
                
                // 找到合适的语音
                const voices = window.speechSynthesis.getVoices();
                const englishVoice = voices.find(voice => voice.lang.includes('en-US'));
                if (englishVoice) {
                    utterance.voice = englishVoice;
                }
                
                // 播放语音
                window.speechSynthesis.speak(utterance);
            }
        }

        // 初始化语音识别
        function initSpeechRecognition() {
            if ('SpeechRecognition' in window || 'webkitSpeechRecognition' in window) {
                const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
                currentState.recognition = new SpeechRecognition();
                currentState.recognition.continuous = false;
                currentState.recognition.interimResults = false;
                currentState.recognition.lang = 'en-US';
                
                currentState.recognition.onresult = (event) => {
                    const transcript = event.results[0][0].transcript.toLowerCase();
                    evaluatePronunciation(transcript);
                };
                
                currentState.recognition.onerror = (event) => {
                    console.error('Speech recognition error:', event.error);
                    stopPronunciationRecording();
                    showAnimalMessage("语音识别出错了，请重试！");
                };
                
                currentState.recognition.onend = () => {
                    if (currentState.recording) {
                        currentState.recognition.start();
                    }
                };
            } else {
                startRecording.disabled = true;
                showAnimalMessage("抱歉，您的浏览器不支持语音识别功能！");
            }
        }

        // 开始发音录音
        function startPronunciationRecording() {
            if (!currentState.recognition) {
                showAnimalMessage("抱歉，语音识别功能不可用！");
                return;
            }
            
            resetPronunciationResult();
            currentState.recording = true;
            
            startRecording.classList.add('hidden');
            stopRecording.classList.remove('hidden');
            recordingStatus.classList.remove('hidden');
            
            try {
                currentState.recognition.start();
            } catch (error) {
                console.error('Error starting recognition:', error);
            }
        }

        // 停止发音录音
        function stopPronunciationRecording() {
            if (!currentState.recognition) return;
            
            currentState.recording = false;
            
            startRecording.classList.remove('hidden');
            stopRecording.classList.add('hidden');
            recordingStatus.classList.add('hidden');
            
            try {
                currentState.recognition.stop();
            } catch (error) {
                console.error('Error stopping recognition:', error);
            }
        }

        // 评估发音
        function evaluatePronunciation(transcript) {
            stopPronunciationRecording();
            
            if (!currentState.currentWord) return;
            
            const targetWord = currentState.currentWord.word.toLowerCase();
            const userWord = transcript.toLowerCase();
            
            // 简单的相似度评分（实际应用中应该使用更复杂的算法）
            let score = calculateSimilarity(targetWord, userWord);
            
            // 确保分数在0-100之间
            score = Math.max(0, Math.min(100, score));
            
            // 显示评分结果
            pronunciationScore.textContent = `${Math.round(score)}%`;
            scoreBar.style.width = `${score}%`;
            
            // 根据分数设置颜色
            if (score >= 80) {
                scoreBar.className = 'bg-accent h-2.5 rounded-full';
                pronunciationFeedback.textContent = "太棒了！发音非常准确！";
                pronunciationFeedback.className = 'mt-2 text-sm text-accent';
            } else if (score >= 60) {
                scoreBar.className = 'bg-yellow-500 h-2.5 rounded-full';
                pronunciationFeedback.textContent = "不错！发音基本准确，继续练习！";
                pronunciationFeedback.className = 'mt-2 text-sm text-yellow-500';
            } else {
                scoreBar.className = 'bg-red-500 h-2.5 rounded-full';
                pronunciationFeedback.textContent = "需要继续练习，尝试更准确地发音！";
                pronunciationFeedback.className = 'mt-2 text-sm text-red-500';
            }
            
            pronunciationResult.classList.remove('hidden');
            
            // 显示动物消息
            if (score >= 80) {
                const messages = [
                    "太棒了！你的发音非常准确！",
                    "真厉害！继续保持！",
                    "哇！你的英语发音真不错！"
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
            } else if (score >= 60) {
                const messages = [
                    "不错！继续练习，你会做得更好！",
                    "很好的尝试！再练习一下吧！",
                    "继续努力，你的发音正在进步！"
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
            } else {
                const messages = [
                    "别灰心，继续练习！",
                    "再试一次，你可以的！",
                    "让我们一起练习这个单词的发音！"
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
            }
        }

        // 计算字符串相似度（简单实现）
        function calculateSimilarity(str1, str2) {
            // 如果完全匹配，返回100分
            if (str1 === str2) return 100;
            
            // 如果用户输入的单词包含目标单词，给80分
            if (str2.includes(str1)) return 80;
            
            // 如果目标单词包含用户输入的单词，给70分
            if (str1.includes(str2)) return 70;
            
            // 计算Levenshtein距离（编辑距离）
            const distance = levenshteinDistance(str1, str2);
            const maxLength = Math.max(str1.length, str2.length);
            const similarity = 100 - (distance / maxLength * 100);
            
            return similarity;
        }

        // 计算Levenshtein距离
        function levenshteinDistance(str1, str2) {
            const matrix = [];
            
            // 初始化矩阵
            for (let i = 0; i <= str2.length; i++) {
                matrix[i] = [i];
            }
            
            for (let j = 0; j <= str1.length; j++) {
                matrix[0][j] = j;
            }
            
            // 填充矩阵
            for (let i = 1; i <= str2.length; i++) {
                for (let j = 1; j <= str1.length; j++) {
                    if (str2.charAt(i - 1) === str1.charAt(j - 1)) {
                        matrix[i][j] = matrix[i - 1][j - 1];
                    } else {
                        matrix[i][j] = Math.min(
                            matrix[i - 1][j - 1] + 1, // 替换
                            matrix[i][j - 1] + 1,     // 插入
                            matrix[i - 1][j] + 1      // 删除
                        );
                    }
                }
            }
            
            return matrix[str2.length][str1.length];
        }

        // 重置发音结果
        function resetPronunciationResult() {
            pronunciationResult.classList.add('hidden');
            pronunciationScore.textContent = '';
            scoreBar.style.width = '0%';
            pronunciationFeedback.textContent = '';
        }

        // 开始听写练习
        function startDictation(count) {
            // 从单词库中随机选择指定数量的单词
            currentState.dictationWords = getRandomWords(count);
            currentState.currentDictationIndex = 0;
            currentState.dictationCorrectCount = 0;
            
            // 显示听写区域
            dictationArea.classList.remove('hidden');
            dictationResult.classList.add('hidden');
            dictationSummary.classList.add('hidden');
            
            // 更新进度
            updateDictationProgress();
            
            // 播放第一个单词
            playCurrentDictationWord();
            
            // 清空输入框
            dictationInput.value = '';
            
            // 显示动物消息
            showAnimalMessage(`听写练习开始！我们将练习${count}个单词。点击喇叭图标听单词发音！`);
        }

        // 从单词库中随机选择单词
        function getRandomWords(count) {
            const shuffled = [...englishWords].sort(() => 0.5 - Math.random());
            return shuffled.slice(0, count);
        }

        // 更新听写进度
        function updateDictationProgress() {
            dictationProgress.textContent = `${currentState.currentDictationIndex + 1}/${currentState.dictationWords.length}`;
        }

        // 播放当前听写单词
        function playCurrentDictationWord() {
            if (currentState.dictationWords.length > 0 && currentState.currentDictationIndex < currentState.dictationWords.length) {
                const word = currentState.dictationWords[currentState.currentDictationIndex];
                speakText(word);
            }
        }

        // 检查听写答案
        function checkDictationAnswer() {
            const userAnswer = dictationInput.value.trim().toLowerCase();
            const correctAnswer = currentState.dictationWords[currentState.currentDictationIndex].toLowerCase();
            
            dictationResult.classList.remove('hidden');
            checkDictation.classList.add('hidden');
            nextDictation.classList.remove('hidden');
            
            if (userAnswer === correctAnswer) {
                // 答案正确
                dictationCorrect.classList.remove('hidden');
                dictationWrong.classList.add('hidden');
                currentState.dictationCorrectCount++;
                
                // 显示动物消息
                const messages = [
                    "太棒了！回答正确！",
                    "真厉害！继续保持！",
                    "很好！下一个单词！"
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
            } else {
                // 答案错误
                dictationCorrect.classList.add('hidden');
                dictationWrong.classList.remove('hidden');
                dictationCorrectAnswer.textContent = correctAnswer;
                
                // 显示动物消息
                const messages = [
                    "没关系，继续练习！",
                    "下一次会更好的！",
                    "别灰心，继续努力！"
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
            }
        }

        // 下一个听写单词
        function nextDictationWord() {
            currentState.currentDictationIndex++;
            
            // 隐藏结果和下一个按钮，显示检查按钮
            dictationResult.classList.add('hidden');
            checkDictation.classList.remove('hidden');
            nextDictation.classList.add('hidden');
            
            // 清空输入框
            dictationInput.value = '';
            
            // 检查是否完成所有单词
            if (currentState.currentDictationIndex >= currentState.dictationWords.length) {
                showDictationSummary();
            } else {
                // 更新进度并播放下一个单词
                updateDictationProgress();
                playCurrentDictationWord();
                
                // 显示动物消息
                showAnimalMessage("下一个单词！点击喇叭图标听发音！");
            }
        }

        // 显示听写总结
        function showDictationSummary() {
            const accuracy = Math.round((currentState.dictationCorrectCount / currentState.dictationWords.length) * 100);
            dictationAccuracy.textContent = `${accuracy}% (${currentState.dictationCorrectCount}/${currentState.dictationWords.length})`;
            
            dictationSummary.classList.remove('hidden');
            checkDictation.classList.add('hidden');
            nextDictation.classList.add('hidden');
            
            // 显示动物消息
            if (accuracy >= 80) {
                const messages = [
                    "太棒了！你的听写成绩非常好！",
                    "真厉害！继续保持！",
                    "优秀的表现！你是英语高手！"
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
            } else if (accuracy >= 60) {
                const messages = [
                    "不错的表现！继续练习！",
                    "很好的尝试！你在进步！",
                    "继续努力，你会做得更好！"
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
            } else {
                const messages = [
                    "别灰心，继续练习！",
                    "每一次练习都会让你进步！",
                    "坚持下去，你会越来越好！"
                ];
                const randomMessage = messages[Math.floor(Math.random() * messages.length)];
                showAnimalMessage(randomMessage);
            }
        }

        // 重置听写区域
        function resetDictationArea() {
            dictationArea.classList.add('hidden');
            dictationResult.classList.add('hidden');
            dictationSummary.classList.add('hidden');
            checkDictation.classList.remove('hidden');
            nextDictation.classList.add('hidden');
            dictationInput.value = '';
        }

        // 初始化应用
        document.addEventListener('DOMContentLoaded', init);
    </script>
</body>
</html>
