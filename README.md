<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Are You Smarter than a SoTA Model?</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
        }

        .header {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.3);
            text-align: center;
            margin-bottom: 30px;
        }

        .header h1 {
            color: #667eea;
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        .header .subtitle {
            color: #666;
            font-size: 1.1em;
        }

        .benchmark-select {
            background: white;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.2);
            margin-bottom: 20px;
        }

        .benchmark-select h2 {
            color: #333;
            margin-bottom: 15px;
        }

        .benchmark-buttons {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .benchmark-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 20px;
            border-radius: 10px;
            font-size: 1.1em;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.2s;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .benchmark-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.3);
        }

        .benchmark-btn small {
            display: block;
            font-size: 0.8em;
            margin-top: 5px;
            opacity: 0.9;
        }

        .quiz-container {
            background: white;
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 8px 30px rgba(0,0,0,0.2);
            display: none;
        }

        .quiz-container.active {
            display: block;
        }

        .progress-bar {
            background: #e0e0e0;
            height: 10px;
            border-radius: 5px;
            margin-bottom: 20px;
            overflow: hidden;
        }

        .progress-fill {
            background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
            height: 100%;
            transition: width 0.3s;
        }

        .question {
            margin-bottom: 25px;
        }

        .question h3 {
            color: #333;
            margin-bottom: 20px;
            line-height: 1.6;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .option {
            background: #f5f5f5;
            padding: 15px 20px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.2s;
            border: 2px solid transparent;
        }

        .option:hover {
            background: #e8e8e8;
            transform: translateX(5px);
        }

        .option.selected {
            background: #667eea;
            color: white;
            border-color: #764ba2;
        }

        .option.correct {
            background: #4caf50;
            color: white;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
        }

        .nav-buttons {
            display: flex;
            justify-content: space-between;
            margin-top: 25px;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 8px;
            font-size: 1em;
            cursor: pointer;
            transition: transform 0.2s;
        }

        .btn:hover {
            transform: scale(1.05);
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .results {
            display: none;
            text-align: center;
        }

        .results.active {
            display: block;
        }

        .score-display {
            font-size: 3em;
            color: #667eea;
            margin: 20px 0;
            font-weight: bold;
        }

        .comparison {
            margin-top: 30px;
            text-align: left;
        }

        .model-comparison {
            background: #f5f5f5;
            padding: 15px;
            border-radius: 8px;
            margin: 10px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .model-name {
            font-weight: bold;
            color: #333;
        }

        .model-score {
            font-size: 1.2em;
            color: #667eea;
        }

        .verdict {
            margin-top: 30px;
            padding: 20px;
            border-radius: 10px;
            font-size: 1.3em;
            font-weight: bold;
        }

        .verdict.win {
            background: #4caf50;
            color: white;
        }

        .verdict.lose {
            background: #f44336;
            color: white;
        }

        .timer {
            text-align: right;
            color: #666;
            font-size: 0.9em;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🤖 Are You Smarter than a SoTA Model?</h1>
            <p class="subtitle">Test your knowledge against state-of-the-art AI models!</p>
        </div>

        <div class="benchmark-select" id="benchmarkSelect">
            <h2>Choose Your Challenge:</h2>
            <div class="benchmark-buttons">
                <button class="benchmark-btn" onclick="startQuiz('mmlu')">
                    📚 MMLU
                    <small>General Knowledge (57 subjects)</small>
                </button>
                <button class="benchmark-btn" onclick="startQuiz('gpqa')">
                    🔬 GPQA
                    <small>Graduate-Level Science</small>
                </button>
                <button class="benchmark-btn" onclick="startQuiz('aime')">
                    ➗ AIME
                    <small>Advanced Mathematics</small>
                </button>
            </div>
        </div>

        <div class="quiz-container" id="quizContainer">
            <div class="timer" id="timer">Time: 0:00</div>
            <div class="progress-bar">
                <div class="progress-fill" id="progressBar"></div>
            </div>
            
            <div class="question">
                <h3 id="questionText"></h3>
                <div class="options" id="optionsContainer"></div>
            </div>

            <div class="nav-buttons">
                <button class="btn" onclick="previousQuestion()" id="prevBtn">Previous</button>
                <button class="btn" onclick="nextQuestion()" id="nextBtn">Next</button>
                <button class="btn" onclick="submitQuiz()" id="submitBtn" style="display: none;">Submit Quiz</button>
            </div>
        </div>

        <div class="quiz-container results" id="resultsContainer">
            <h2>Your Results</h2>
            <div class="score-display" id="scoreDisplay"></div>
            
            <div class="comparison">
                <h3>How do you compare to SoTA models?</h3>
                <div id="modelComparisons"></div>
            </div>

            <div class="verdict" id="verdict"></div>

            <button class="btn" onclick="location.reload()" style="margin-top: 30px;">Try Another Benchmark</button>
        </div>
    </div>

    <script>
        const benchmarks = {
            mmlu: {
                name: "MMLU (Massive Multitask Language Understanding)",
                models: [
                    { name: "Claude 3.5 Sonnet", score: 88 },
                    { name: "GPT-4o", score: 88 },
                    { name: "Llama 3.1 405B", score: 88 },
                    { name: "GPT-4.1", score: 90.2 },
                    { name: "Gemini 2.5 Pro", score: 87.3 }
                ],
                questions: [
                    {
                        q: "What is the embryological origin of the hyoid bone?",
                        options: ["The first pharyngeal arch", "The first and second pharyngeal arches", "The second pharyngeal arch", "The second and third pharyngeal arches"],
                        correct: 3
                    },
                    {
                        q: "In economics, what does GDP stand for?",
                        options: ["Gross Domestic Product", "General Development Plan", "Global Distribution Protocol", "Governmental Debt Payment"],
                        correct: 0
                    },
                    {
                        q: "Which programming paradigm is Python primarily based on?",
                        options: ["Functional programming", "Object-oriented programming", "Logic programming", "Assembly programming"],
                        correct: 1
                    },
                    {
                        q: "What is the capital of Australia?",
                        options: ["Sydney", "Melbourne", "Canberra", "Brisbane"],
                        correct: 2
                    },
                    {
                        q: "Which element has the atomic number 6?",
                        options: ["Nitrogen", "Carbon", "Oxygen", "Helium"],
                        correct: 1
                    },
                    {
                        q: "In which year did World War II end?",
                        options: ["1943", "1944", "1945", "1946"],
                        correct: 2
                    },
                    {
                        q: "What is the speed of light in vacuum?",
                        options: ["299,792 km/s", "300,000 km/s", "299,792,458 m/s", "Both A and C"],
                        correct: 3
                    },
                    {
                        q: "Which of these is NOT a primary color in the RGB color model?",
                        options: ["Red", "Green", "Yellow", "Blue"],
                        correct: 2
                    },
                    {
                        q: "What is the derivative of x² with respect to x?",
                        options: ["x", "2x", "x²/2", "2"],
                        correct: 1
                    },
                    {
                        q: "Which planet in our solar system has the most moons?",
                        options: ["Jupiter", "Saturn", "Neptune", "Uranus"],
                        correct: 1
                    }
                ]
            },
            gpqa: {
                name: "GPQA (Graduate-Level Google-Proof Q&A)",
                models: [
                    { name: "Gemini 3 Pro", score: 91.9 },
                    { name: "GPT-5.1", score: 88.1 },
                    { name: "Grok 4", score: 87.5 },
                    { name: "GPT-5", score: 87.3 },
                    { name: "Claude 3.5 Sonnet", score: 59.4 }
                ],
                questions: [
                    {
                        q: "A reaction of a liquid organic compound at 80°C and 20 bar for 24 hours shows NMR signals shifting downfield by 3-4 units. Which periodic element compounds are most likely catalysts?",
                        options: ["A metal compound from the fifth period", "A metal compound from the fourth period", "A halogen from the sixth period", "A noble gas from the third period"],
                        correct: 0
                    },
                    {
                        q: "In quantum mechanics, which operator commutes with the Hamiltonian for a free particle?",
                        options: ["Position operator", "Momentum operator", "Angular momentum operator", "Spin operator"],
                        correct: 1
                    },
                    {
                        q: "What is the primary mechanism by which CRISPR-Cas9 achieves gene editing?",
                        options: ["Homologous recombination", "Non-homologous end joining", "Base excision repair", "Both A and B"],
                        correct: 3
                    },
                    {
                        q: "In organic chemistry, which reaction mechanism is most likely for a tertiary alkyl halide reacting with a weak nucleophile?",
                        options: ["SN1", "SN2", "E1", "E2"],
                        correct: 0
                    },
                    {
                        q: "What is the ground state electron configuration of Iron (Fe)?",
                        options: ["[Ar] 3d⁶ 4s²", "[Ar] 3d⁷ 4s¹", "[Ar] 3d⁸", "[Ar] 4s² 3d⁶"],
                        correct: 0
                    },
                    {
                        q: "In thermodynamics, which Maxwell relation relates entropy and volume?",
                        options: ["(∂S/∂V)_T = (∂P/∂T)_V", "(∂S/∂P)_T = -(∂V/∂T)_P", "(∂T/∂V)_S = -(∂P/∂S)_V", "None of the above"],
                        correct: 0
                    },
                    {
                        q: "What is the primary structural difference between DNA and RNA?",
                        options: ["RNA has uracil instead of thymine", "RNA is single-stranded", "RNA has a 2'-OH group on the ribose", "All of the above"],
                        correct: 3
                    },
                    {
                        q: "In particle physics, which force is mediated by gluons?",
                        options: ["Electromagnetic force", "Weak nuclear force", "Strong nuclear force", "Gravitational force"],
                        correct: 2
                    }
                ]
            },
            aime: {
                name: "AIME (American Invitational Mathematics Examination)",
                models: [
                    { name: "Gemini 3 Pro", score: 100 },
                    { name: "Kimi K2 Thinking", score: 99.1 },
                    { name: "GPT-5.1", score: 94 },
                    { name: "OpenAI o3", score: 98.4 },
                    { name: "Claude 4 Opus", score: 75.5 }
                ],
                questions: [
                    {
                        q: "If x + y = 10 and xy = 21, what is x² + y²?",
                        options: ["58", "79", "100", "121"],
                        correct: 0
                    },
                    {
                        q: "How many positive integers less than 1000 are divisible by 7 but not by 11?",
                        options: ["130", "142", "143", "117"],
                        correct: 0
                    },
                    {
                        q: "A circle has a radius of 5. What is the area of the largest square that can fit inside it?",
                        options: ["25", "50", "100", "75"],
                        correct: 1
                    },
                    {
                        q: "If log₂(x) + log₂(x-3) = 2, what is x?",
                        options: ["1", "4", "5", "7"],
                        correct: 1
                    },
                    {
                        q: "How many ways can you arrange the letters in the word MATHEMATICS?",
                        options: ["4,989,600", "2,494,800", "39,916,800", "1,247,400"],
                        correct: 0
                    },
                    {
                        q: "What is the sum of all positive two-digit numbers that are divisible by 3?",
                        options: ["1635", "1665", "1485", "1515"],
                        correct: 0
                    },
                    {
                        q: "A triangle has sides of length 5, 12, and 13. What is its area?",
                        options: ["30", "60", "25", "50"],
                        correct: 0
                    },
                    {
                        q: "If f(x) = 2x + 3 and g(x) = x², what is f(g(2))?",
                        options: ["11", "13", "19", "17"],
                        correct: 0
                    }
                ]
            }
        };

        let currentBenchmark = null;
        let currentQuestion = 0;
        let userAnswers = [];
        let startTime = null;
        let timerInterval = null;

        function startQuiz(benchmark) {
            currentBenchmark = benchmark;
            currentQuestion = 0;
            userAnswers = new Array(benchmarks[benchmark].questions.length).fill(null);
            startTime = Date.now();
            
            document.getElementById('benchmarkSelect').style.display = 'none';
            document.getElementById('quizContainer').classList.add('active');
            
            startTimer();
            displayQuestion();
        }

        function startTimer() {
            timerInterval = setInterval(() => {
                const elapsed = Math.floor((Date.now() - startTime) / 1000);
                const minutes = Math.floor(elapsed / 60);
                const seconds = elapsed % 60;
                document.getElementById('timer').textContent = 
                    `Time: ${minutes}:${seconds.toString().padStart(2, '0')}`;
            }, 1000);
        }

        function displayQuestion() {
            const q = benchmarks[currentBenchmark].questions[currentQuestion];
            const total = benchmarks[currentBenchmark].questions.length;
            
            document.getElementById('questionText').textContent = 
                `Question ${currentQuestion + 1} of ${total}: ${q.q}`;
            
            const optionsHtml = q.options.map((opt, idx) => 
                `<div class="option ${userAnswers[currentQuestion] === idx ? 'selected' : ''}" 
                      onclick="selectOption(${idx})">${String.fromCharCode(65 + idx)}) ${opt}</div>`
            ).join('');
            
            document.getElementById('optionsContainer').innerHTML = optionsHtml;
            
            const progress = ((currentQuestion + 1) / total) * 100;
            document.getElementById('progressBar').style.width = progress + '%';
            
            document.getElementById('prevBtn').disabled = currentQuestion === 0;
            document.getElementById('nextBtn').style.display = 
                currentQuestion === total - 1 ? 'none' : 'inline-block';
            document.getElementById('submitBtn').style.display = 
                currentQuestion === total - 1 ? 'inline-block' : 'none';
        }

        function selectOption(idx) {
            userAnswers[currentQuestion] = idx;
            displayQuestion();
        }

        function nextQuestion() {
            if (currentQuestion < benchmarks[currentBenchmark].questions.length - 1) {
                currentQuestion++;
                displayQuestion();
            }
        }

        function previousQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                displayQuestion();
            }
        }

        function submitQuiz() {
            clearInterval(timerInterval);
            
            const questions = benchmarks[currentBenchmark].questions;
            const correctCount = userAnswers.filter((ans, idx) => 
                ans === questions[idx].correct
            ).length;
            
            const userScore = (correctCount / questions.length) * 100;
            
            document.getElementById('quizContainer').classList.remove('active');
            document.getElementById('resultsContainer').classList.add('active');
            
            document.getElementById('scoreDisplay').textContent = 
                `${userScore.toFixed(1)}% (${correctCount}/${questions.length})`;
            
            const comparisons = benchmarks[currentBenchmark].models
                .sort((a, b) => b.score - a.score)
                .map(model => {
                    const emoji = userScore >= model.score ? '✅' : '❌';
                    return `
                        <div class="model-comparison">
                            <span class="model-name">${emoji} ${model.name}</span>
                            <span class="model-score">${model.score}%</span>
                        </div>
                    `;
                }).join('');
            
            document.getElementById('modelComparisons').innerHTML = comparisons;
            
            const topModel = benchmarks[currentBenchmark].models[0];
            const verdictEl = document.getElementById('verdict');
            
            if (userScore >= topModel.score) {
                verdictEl.className = 'verdict win';
                verdictEl.textContent = `🎉 Incredible! You beat ${topModel.name}! You're smarter than SoTA!`;
            } else {
                verdictEl.className = 'verdict lose';
                const betterThan = benchmarks[currentBenchmark].models.filter(m => userScore >= m.score).length;
                if (betterThan > 0) {
                    verdictEl.textContent = `👏 Great job! You scored better than ${betterThan} SoTA model(s)!`;
                } else {
                    verdictEl.textContent = `💪 Keep practicing! The AI models are tough competition, but you're on your way!`;
                }
            }
        }
    </script>
</body>
</html>
