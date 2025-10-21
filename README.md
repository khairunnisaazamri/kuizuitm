<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fiqh Muamalat Quiz</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a5e1a 0%, #0d8b37 100%);
            color: #333;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            max-width: 800px;
            width: 100%;
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(to right, #0d8b37, #1a5e1a);
            color: white;
            padding: 25px;
            text-align: center;
            position: relative;
        }
        
        .header h1 {
            font-size: 28px;
            margin-bottom: 10px;
        }
        
        .header p {
            font-size: 16px;
            opacity: 0.9;
        }
        
        .islamic-pattern {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0.1;
            background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zM32 63c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm57-13c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-9-21c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM60 91c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM35 41c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM12 60c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2z' fill='%23ffffff' fill-opacity='1' fill-rule='evenodd'/%3E%3C/svg%3E");
        }
        
        .content {
            padding: 30px;
        }
        
        .quiz-container {
            margin-bottom: 30px;
        }
        
        .question {
            font-size: 20px;
            margin-bottom: 20px;
            font-weight: 600;
            color: #1a5e1a;
            line-height: 1.4;
        }
        
        .options {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 25px;
        }
        
        .option {
            padding: 15px;
            background-color: #f5f9f5;
            border: 2px solid #e0eae0;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 16px;
        }
        
        .option:hover {
            background-color: #e8f4e8;
            border-color: #0d8b37;
        }
        
        .option.selected {
            background-color: #d4edda;
            border-color: #0d8b37;
            color: #155724;
        }
        
        .option.correct {
            background-color: #d4edda;
            border-color: #28a745;
            color: #155724;
        }
        
        .option.incorrect {
            background-color: #f8d7da;
            border-color: #dc3545;
            color: #721c24;
        }
        
        .navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
        }
        
        button {
            padding: 12px 25px;
            background-color: #0d8b37;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: background-color 0.3s;
        }
        
        button:hover {
            background-color: #1a5e1a;
        }
        
        button:disabled {
            background-color: #6c757d;
            cursor: not-allowed;
        }
        
        .result {
            text-align: center;
            padding: 20px;
            display: none;
        }
        
        .result h2 {
            color: #1a5e1a;
            margin-bottom: 15px;
        }
        
        .score {
            font-size: 24px;
            font-weight: bold;
            color: #0d8b37;
            margin: 20px 0;
        }
        
        .feedback {
            background-color: #f8f9fa;
            padding: 15px;
            border-radius: 8px;
            margin-top: 20px;
            text-align: left;
        }
        
        .feedback h3 {
            color: #1a5e1a;
            margin-bottom: 10px;
        }
        
        .progress {
            display: flex;
            justify-content: center;
            margin-bottom: 20px;
        }
        
        .progress-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background-color: #e0eae0;
            margin: 0 5px;
        }
        
        .progress-dot.active {
            background-color: #0d8b37;
        }
        
        .progress-dot.correct {
            background-color: #28a745;
        }
        
        .progress-dot.incorrect {
            background-color: #dc3545;
        }
        
        @media (max-width: 600px) {
            .header h1 {
                font-size: 22px;
            }
            
            .question {
                font-size: 18px;
            }
            
            .option {
                padding: 12px;
                font-size: 15px;
            }
            
            button {
                padding: 10px 20px;
                font-size: 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="islamic-pattern"></div>
            <h1>Fiqh Muamalat Quiz</h1>
            <p>Test your knowledge of Islamic Commercial Jurisprudence</p>
        </div>
        
        <div class="content">
            <div class="progress" id="progress-container">
                <!-- Progress dots will be generated by JavaScript -->
            </div>
            
            <div class="quiz-container" id="quiz-container">
                <div class="question" id="question">Loading question...</div>
                <div class="options" id="options">
                    <!-- Options will be generated by JavaScript -->
                </div>
                
                <div class="navigation">
                    <button id="prev-btn" disabled>Previous</button>
                    <button id="next-btn">Next</button>
                    <button id="submit-btn" style="display: none;">Submit Quiz</button>
                </div>
            </div>
            
            <div class="result" id="result">
                <h2>Quiz Completed!</h2>
                <div class="score" id="score">Your Score: 0/3</div>
                <div class="feedback" id="feedback">
                    <h3>Answer Explanations:</h3>
                    <!-- Feedback will be generated by JavaScript -->
                </div>
                <button id="restart-btn">Restart Quiz</button>
            </div>
        </div>
    </div>

    <script>
        // Quiz data
        const quizData = [
            {
                question: "Which foundational fiqh principle means 'profit comes with liability' and ensures risk-sharing in Islamic finance?",
                options: [
                    "Al-kharaj bil-daman",
                    "Al-ghurm bil-ghunm",
                    "Al-yadin al-ulya",
                    "Tasarruf al-imam"
                ],
                correct: 1,
                explanation: "The principle 'Al-ghurm bil-ghunm' (الغرم بالغنم) establishes that entitlement to profit is contingent upon bearing the risk of loss, forming the foundation of risk-sharing in Islamic finance."
            },
            {
                question: "In Islamic banking, which contract provides a Shariah-compliant alternative to conventional loans through cost-plus sale?",
                options: [
                    "Mudarabah",
                    "Ijarah",
                    "Musharakah",
                    "Murabahah"
                ],
                correct: 3,
                explanation: "Murabahah is a cost-plus sale contract where the seller discloses the cost and adds an agreed-upon profit margin, providing a Shariah-compliant alternative to interest-based loans."
            },
            {
                question: "When evaluating cryptocurrency from a fiqh perspective, which classical contract rules are most relevant for analysis?",
                options: [
                    "Bay' al-salam",
                    "Bay' al-sarf",
                    "Ijarah",
                    "Rahn"
                ],
                correct: 1,
                explanation: "Bay' al-sarf rules governing currency exchange are most relevant for cryptocurrency analysis as they address issues of riba (interest), gharar (uncertainty), and immediate possession in monetary transactions."
            }
        ];

        // DOM Elements
        const quizContainer = document.getElementById('quiz-container');
        const questionElement = document.getElementById('question');
        const optionsElement = document.getElementById('options');
        const prevButton = document.getElementById('prev-btn');
        const nextButton = document.getElementById('next-btn');
        const submitButton = document.getElementById('submit-btn');
        const resultContainer = document.getElementById('result');
        const scoreElement = document.getElementById('score');
        const feedbackElement = document.getElementById('feedback');
        const restartButton = document.getElementById('restart-btn');
        const progressContainer = document.getElementById('progress-container');

        // Quiz state
        let currentQuestion = 0;
        let userAnswers = Array(quizData.length).fill(null);
        let quizCompleted = false;

        // Initialize the quiz
        function initQuiz() {
            createProgressDots();
            showQuestion();
            updateNavigation();
        }

        // Create progress dots
        function createProgressDots() {
            progressContainer.innerHTML = '';
            quizData.forEach((_, index) => {
                const dot = document.createElement('div');
                dot.classList.add('progress-dot');
                if (index === currentQuestion) {
                    dot.classList.add('active');
                }
                progressContainer.appendChild(dot);
            });
        }

        // Update progress dots
        function updateProgressDots() {
            const dots = progressContainer.querySelectorAll('.progress-dot');
            dots.forEach((dot, index) => {
                dot.classList.remove('active', 'correct', 'incorrect');
                
                if (index === currentQuestion) {
                    dot.classList.add('active');
                }
                
                if (userAnswers[index] !== null) {
                    if (userAnswers[index] === quizData[index].correct) {
                        dot.classList.add('correct');
                    } else {
                        dot.classList.add('incorrect');
                    }
                }
            });
        }

        // Display current question
        function showQuestion() {
            const question = quizData[currentQuestion];
            questionElement.textContent = question.question;
            
            optionsElement.innerHTML = '';
            question.options.forEach((option, index) => {
                const optionElement = document.createElement('div');
                optionElement.classList.add('option');
                if (userAnswers[currentQuestion] === index) {
                    optionElement.classList.add('selected');
                }
                optionElement.textContent = option;
                optionElement.addEventListener('click', () => selectOption(index));
                optionsElement.appendChild(optionElement);
            });
            
            updateProgressDots();
        }

        // Select an option
        function selectOption(index) {
            userAnswers[currentQuestion] = index;
            showQuestion();
            updateNavigation();
        }

        // Update navigation buttons
        function updateNavigation() {
            prevButton.disabled = currentQuestion === 0;
            
            if (currentQuestion === quizData.length - 1) {
                nextButton.style.display = 'none';
                submitButton.style.display = 'inline-block';
            } else {
                nextButton.style.display = 'inline-block';
                submitButton.style.display = 'none';
            }
            
            // Enable submit only if all questions are answered
            submitButton.disabled = userAnswers.includes(null);
        }

        // Navigate to next question
        function nextQuestion() {
            if (currentQuestion < quizData.length - 1) {
                currentQuestion++;
                showQuestion();
                updateNavigation();
            }
        }

        // Navigate to previous question
        function prevQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                showQuestion();
                updateNavigation();
            }
        }

        // Submit the quiz
        function submitQuiz() {
            quizCompleted = true;
            
            // Calculate score
            let score = 0;
            userAnswers.forEach((answer, index) => {
                if (answer === quizData[index].correct) {
                    score++;
                }
            });
            
            // Display results
            scoreElement.textContent = `Your Score: ${score}/${quizData.length}`;
            
            // Display feedback
            let feedbackHTML = '<h3>Answer Explanations:</h3>';
            quizData.forEach((question, index) => {
                const userAnswer = userAnswers[index];
                const isCorrect = userAnswer === question.correct;
                
                feedbackHTML += `
                    <div style="margin-bottom: 20px; padding-bottom: 15px; border-bottom: 1px solid #e0e0e0;">
                        <p><strong>Question ${index + 1}:</strong> ${question.question}</p>
                        <p style="color: ${isCorrect ? '#28a745' : '#dc3545'}; margin: 8px 0;">
                            <strong>Your answer:</strong> ${question.options[userAnswer]} 
                            ${isCorrect ? '✓' : '✗'}
                        </p>
                        ${!isCorrect ? `<p style="color: #28a745;"><strong>Correct answer:</strong> ${question.options[question.correct]}</p>` : ''}
                        <p style="margin-top: 8px;"><strong>Explanation:</strong> ${question.explanation}</p>
                    </div>
                `;
            });
            
            feedbackElement.innerHTML = feedbackHTML;
            
            // Show result container, hide quiz container
            quizContainer.style.display = 'none';
            resultContainer.style.display = 'block';
        }

        // Restart the quiz
        function restartQuiz() {
            currentQuestion = 0;
            userAnswers = Array(quizData.length).fill(null);
            quizCompleted = false;
            
            quizContainer.style.display = 'block';
            resultContainer.style.display = 'none';
            
            initQuiz();
        }

        // Event listeners
        prevButton.addEventListener('click', prevQuestion);
        nextButton.addEventListener('click', nextQuestion);
        submitButton.addEventListener('click', submitQuiz);
        restartButton.addEventListener('click', restartQuiz);

        // Initialize the quiz
        initQuiz();
    </script>
</body>
</html>
