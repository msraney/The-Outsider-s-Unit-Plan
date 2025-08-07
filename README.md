<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Outsiders Unit Plan Infographic</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 350px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }
        .flowchart-step {
            border-left: 4px solid #48CAE4;
            transition: all 0.3s ease-in-out;
        }
        .flowchart-step:hover {
            transform: translateX(10px);
            background-color: #e0f7fa;
        }
        .flowchart-arrow {
            color: #48CAE4;
            font-size: 2rem;
            line-height: 1;
        }
        .text-deep-blue { color: #004E89; }
        .text-medium-blue { color: #0077B6; }
        .text-light-blue { color: #48CAE4; }
        .bg-deep-blue { background-color: #004E89; }
        .bg-medium-blue { background-color: #0077B6; }
        .bg-light-blue { background-color: #48CAE4; }
        .bg-very-light-blue { background-color: #ADE8F4; }
        .bg-almost-white-blue { background-color: #CAF0F8; }
        .border-light-blue { border-color: #48CAE4; }

        /* Modal styles */
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            overflow: auto;
            background-color: rgba(0,0,0,0.6);
            backdrop-filter: blur(5px);
            -webkit-backdrop-filter: blur(5px);
            justify-content: center;
            align-items: center;
        }
        .modal-content {
            background-color: #fefefe;
            margin: auto;
            padding: 2rem;
            border-radius: 0.75rem;
            box-shadow: 0 10px 15px rgba(0,0,0,0.2);
            width: 90%;
            max-width: 700px;
            position: relative;
        }
        .close-button {
            color: #aaa;
            position: absolute;
            top: 1rem;
            right: 1.5rem;
            font-size: 1.75rem;
            font-weight: bold;
            cursor: pointer;
        }
        .close-button:hover,
        .close-button:focus {
            color: #000;
            text-decoration: none;
            cursor: pointer;
        }
        .spinner {
            border: 4px solid rgba(0, 0, 0, 0.1);
            border-left-color: #0077B6;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            animation: spin 1s linear infinite;
            display: inline-block;
            vertical-align: middle;
            margin-right: 0.5rem;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="text-gray-800">

    <header class="bg-deep-blue text-white text-center py-12 px-4">
        <h1 class="text-4xl md:text-5xl font-black tracking-tight">The Outsiders: A Unit Plan</h1>
        <p class="mt-4 text-lg md:text-xl max-w-3xl mx-auto text-blue-100">A visual guide to an 8th-grade ELA unit on identity, loyalty, and the struggle to belong.</p>
    </header>

    <main class="container mx-auto p-4 md:p-8">
        
        <section id="overview" class="mb-16">
            <h2 class="text-3xl font-bold text-center mb-8 text-deep-blue">Unit at a Glance</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
                <div class="bg-white p-8 rounded-lg shadow-lg">
                    <p class="text-6xl font-black text-light-blue">8</p>
                    <p class="mt-2 text-xl font-bold text-medium-blue">Grade Level</p>
                </div>
                <div class="bg-white p-8 rounded-lg shadow-lg">
                    <p class="text-6xl font-black text-light-blue">6</p>
                    <p class="mt-2 text-xl font-bold text-medium-blue">Weeks</p>
                </div>
                <div class="bg-white p-8 rounded-lg shadow-lg">
                    <p class="mt-2 text-xl font-bold text-medium-blue">Supplementary Texts</p>
                    <p class="text-6xl font-black text-light-blue">9</p>
                </div>
            </div>
        </section>

        <section id="essential-questions" class="bg-white rounded-lg shadow-lg p-8 mb-16">
            <h2 class="text-3xl font-bold text-center mb-8 text-deep-blue">Driving the Inquiry: Essential Questions</h2>
            <div class="space-y-4">
                <p class="text-lg bg-almost-white-blue p-4 rounded-md">🤔 What shapes our identity—our choices or our circumstances?</p>
                <p class="text-lg bg-almost-white-blue p-4 rounded-md">🏷️ How do social labels influence the way we see others and ourselves?</p>
                <p class="text-lg bg-almost-white-blue p-4 rounded-md">💪 What does it mean to be “tough” or “cool”?</p>
                <p class="text-lg bg-almost-white-blue p-4 rounded-md">⚖️ Is revenge ever justified?</p>
                <p class="text-lg bg-almost-white-blue p-4 rounded-md">🤝 What role does empathy play in bridging divides?</p>
            </div>
        </section>

        <section id="texts" class="mb-16">
            <h2 class="text-3xl font-bold text-center mb-2 text-deep-blue">The Textual Universe</h2>
            <p class="text-center text-gray-600 mb-8 max-w-2xl mx-auto">This unit pairs the core novel with a variety of supplementary texts to explore themes from multiple angles. The texts are a mix of genres, providing rich opportunities for analysis and connection.</p>
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
                <div class="bg-white rounded-lg shadow-lg p-8">
                    <h3 class="text-2xl font-bold text-center mb-4 text-medium-blue">Supplementary Text Types</h3>
                    <div class="chart-container">
                        <canvas id="textTypesChart"></canvas>
                    </div>
                    <p class="mt-4 text-center text-gray-600">The unit balances poetic, informational, and philosophical texts to provide a well-rounded exploration of the core concepts.</p>
                </div>
                <div class="bg-white rounded-lg shadow-lg p-8">
                    <h3 class="text-2xl font-bold text-center mb-4 text-medium-blue">Core & Thematic Connections</h3>
                    <div class="text-center mb-4">
                        <div class="inline-block bg-deep-blue text-white font-bold py-3 px-6 rounded-full shadow-md">The Outsiders</div>
                    </div>
                    <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 text-center">
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="Self-Concept"><strong>"Self-Concept"</strong><br><span class="text-sm text-gray-600">Identity</span></div>
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="Herd Behavior"><strong>"Herd Behavior"</strong><br><span class="text-sm text-gray-600">Conformity</span></div>
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="We Real Cool"><strong>"We Real Cool"</strong><br><span class="text-sm text-gray-600">Rebellion</span></div>
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="Nothing Gold Can Stay"><strong>"Nothing Gold Can Stay"</strong><br><span class="text-sm text-gray-600">Innocence</span></div>
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="what love isn't"><strong>"what love isn't"</strong><br><span class="text-sm text-gray-600">Tough Love</span></div>
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="Of Revenge"><strong>"Of Revenge"</strong><br><span class="text-sm text-gray-600">Justice</span></div>
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="Healing 'Brick City'"><strong>"Healing 'Brick City'"</strong><br><span class="text-sm text-gray-600">Resilience</span></div>
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="O Captain! My Captain!"><strong>"O Captain! My Captain!"</strong><br><span class="text-sm text-gray-600">Loss</span></div>
                        <div class="bg-blue-50 p-3 rounded-md" data-text-name="If"><strong>"If"</strong><br><span class="text-sm text-gray-600">Strength</span></div>
                    </div>
                    <div class="text-center mt-8 space-x-4">
                        <button id="openQuestionModal" class="bg-light-blue hover:bg-medium-blue text-white font-bold py-3 px-6 rounded-full shadow-lg transition duration-300 ease-in-out">
                            ✨ Generate Discussion Questions
                        </button>
                        <button id="openSummaryModal" class="bg-light-blue hover:bg-medium-blue text-white font-bold py-3 px-6 rounded-full shadow-lg transition duration-300 ease-in-out">
                            ✨ Summarize Text
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <section id="learning-plan" class="mb-16">
            <h2 class="text-3xl font-bold text-center mb-8 text-deep-blue">The Learning Journey (WHERETO)</h2>
            <div class="bg-white rounded-lg shadow-lg p-8 max-w-4xl mx-auto">
                <div class="space-y-4">
                    <div class="flowchart-step pl-6 py-4">
                        <h3 class="text-2xl font-bold text-medium-blue">W<span class="text-lg font-normal text-gray-600">here is it going?</span></h3>
                        <p>Introduce unit goals and essential questions with an anticipation guide.</p>
                    </div>
                    <div class="text-center flowchart-arrow">↓</div>
                    <div class="flowchart-step pl-6 py-4">
                        <h3 class="text-2xl font-bold text-medium-blue">H<span class="text-lg font-normal text-gray-600">ook the students</span></h3>
                        <p>Engage with compelling media on social divides and youth culture.</p>
                    </div>
                    <div class="text-center flowchart-arrow">↓</div>
                    <div class="flowchart-step pl-6 py-4">
                        <h3 class="text-2xl font-bold text-medium-blue">E<span class="text-lg font-normal text-gray-600">xplore and Equip</span></h3>
                        <p>Dive into *The Outsiders* and supplementary texts through guided reading, analysis, and discussion.</p>
                    </div>
                    <div class="text-center flowchart-arrow">↓</div>
                    <div class="flowchart-step pl-6 py-4">
                        <h3 class="text-2xl font-bold text-medium-blue">R<span class="text-lg font-normal text-gray-600">ethink and Revise</span></h3>
                        <p>Deepen understanding through Socratic seminars and revision of initial ideas.</p>
                    </div>
                     <div class="text-center flowchart-arrow">↓</div>
                    <div class="flowchart-step pl-6 py-4">
                        <h3 class="text-2xl font-bold text-medium-blue">E<span class="text-lg font-normal text-gray-600">xhibit and Evaluate</span></h3>
                        <p>Students work on their chosen culminating performance task with peer feedback.</p>
                    </div>
                     <div class="text-center flowchart-arrow">↓</div>
                    <div class="flowchart-step pl-6 py-4">
                        <h3 class="text-2xl font-bold text-medium-blue">T<span class="text-lg font-normal text-gray-600">ailor to student needs</span></h3>
                        <p>Offer choice in tasks and provide differentiated support.</p>
                    </div>
                     <div class="text-center flowchart-arrow">↓</div>
                    <div class="flowchart-step pl-6 py-4">
                        <h3 class="text-2xl font-bold text-medium-blue">O<span class="text-lg font-normal text-gray-600">rganize for engagement</span></h3>
                        <p>Structure activities with a mix of collaborative, individual, and peer-to-peer work.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="assessment" class="mb-16">
            <h2 class="text-3xl font-bold text-center mb-2 text-deep-blue">Assessing Understanding</h2>
            <p class="text-center text-gray-600 mb-8 max-w-2xl mx-auto">Assessment is a blend of formative checks and summative performance tasks, giving students multiple ways to demonstrate their learning.</p>
             <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
                <div class="bg-white rounded-lg shadow-lg p-8">
                    <h3 class="text-2xl font-bold text-center mb-4 text-medium-blue">Assessment Breakdown</h3>
                    <div class="chart-container">
                        <canvas id="assessmentChart"></canvas>
                    </div>
                    <p class="mt-4 text-center text-gray-600">The unit places a strong emphasis on formative evidence to guide learning towards the final performance tasks.</p>
                </div>
                <div class="bg-white rounded-lg shadow-lg p-8">
                    <h3 class="text-2xl font-bold text-center mb-4 text-medium-blue">Culminating Task Options</h3>
                    <div class="space-y-4">
                        <div class="border-l-4 border-light-blue pl-4 py-2">
                            <h4 class="font-bold text-lg">📝 Argumentative Essay</h4>
                            <p class="text-gray-700">Analyze if violence is ever justified for loyalty or justice.</p>
                        </div>
                        <div class="border-l-4 border-light-blue pl-4 py-2">
                            <h4 class="font-bold text-lg">🎨 Character Portfolio</h4>
                            <p class="text-gray-700">Explore a character's identity through reflective narrative and artifacts.</p>
                        </div>
                        <div class="border-l-4 border-light-blue pl-4 py-2">
                            <h4 class="font-bold text-lg">🎭 Creative Rewrite</h4>
                            <p class="text-gray-700">Rewrite key scenes to explore alternate choices and their consequences.</p>
                        </div>
                         <div class="border-l-4 border-light-blue pl-4 py-2">
                            <h4 class="font-bold text-lg">🎤 PSA / Slam Poem</h4>
                            <p class="text-gray-700">Create a persuasive piece on the value of innocence and change.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="outcomes" class="bg-deep-blue text-white rounded-lg shadow-lg p-8">
            <h2 class="text-3xl font-bold text-center mb-8">Student Learning Outcomes</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 text-lg">
                <div class="flex items-center space-x-3 bg-medium-blue p-4 rounded-md">
                    <span class="text-2xl">🧠</span>
                    <p><strong>Analyze</strong> how choices and circumstances shape identity.</p>
                </div>
                <div class="flex items-center space-x-3 bg-medium-blue p-4 rounded-md">
                    <span class="text-2xl">🔍</span>
                    <p><strong>Examine</strong> the impact of social labels and group affiliation.</p>
                </div>
                <div class="flex items-center space-x-3 bg-medium-blue p-4 rounded-md">
                    <span class="text-2xl">⚖️</span>
                    <p><strong>Evaluate</strong> the complexities of loyalty, justice, and revenge.</p>
                </div>
                <div class="flex items-center space-x-3 bg-medium-blue p-4 rounded-md">
                    <span class="text-2xl">📚</span>
                    <p><strong>Interpret</strong> thematic elements across different texts.</p>
                </div>
                <div class="flex items-center space-x-3 bg-medium-blue p-4 rounded-md">
                    <span class="text-2xl">✍️</span>
                    <p><strong>Write</strong> effective argumentative and narrative pieces.</p>
                </div>
                <div class="flex items-center space-x-3 bg-medium-blue p-4 rounded-md">
                    <span class="text-2xl">🗣️</span>
                    <p><strong>Engage</strong> in clear and respectful collaborative discussions.</p>
                </div>
            </div>
        </section>
    </main>

    <footer class="text-center py-6 bg-gray-200 mt-12">
        <p class="text-gray-600">Infographic generated based on the 8th Grade ELA Unit Plan for *The Outsiders*.</p>
    </footer>

    <!-- Discussion Question Modal -->
    <div id="questionModal" class="modal">
        <div class="modal-content">
            <span class="close-button" id="closeQuestionModal">&times;</span>
            <h3 class="text-2xl font-bold text-center mb-4 text-deep-blue">Generate Discussion Questions</h3>
            <div class="mb-4">
                <label for="textSelect" class="block text-gray-700 text-sm font-bold mb-2">Select a Text:</label>
                <select id="textSelect" class="shadow border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline">
                    <!-- Options will be populated by JS -->
                </select>
            </div>
            <div class="text-center mb-4">
                <button id="generateQuestionsBtn" class="bg-light-blue hover:bg-medium-blue text-white font-bold py-2 px-4 rounded-full shadow-md transition duration-300 ease-in-out">
                    <span id="spinnerQuestions" class="spinner hidden"></span> Generate Questions
                </button>
            </div>
            <div id="questionsOutput" class="mt-6 p-4 bg-almost-white-blue rounded-md border border-light-blue min-h-[100px] max-h-[300px] overflow-y-auto">
                <p class="text-gray-600 text-center">Questions will appear here.</p>
            </div>
        </div>
    </div>

    <!-- Summarize Text Modal -->
    <div id="summaryModal" class="modal">
        <div class="modal-content">
            <span class="close-button" id="closeSummaryModal">&times;</span>
            <h3 class="text-2xl font-bold text-center mb-4 text-deep-blue">Summarize Text</h3>
            <div class="mb-4">
                <label for="summaryTextSelect" class="block text-gray-700 text-sm font-bold mb-2">Select a Text to Summarize:</label>
                <select id="summaryTextSelect" class="shadow border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline">
                    <!-- Options will be populated by JS -->
                </select>
            </div>
            <div class="text-center mb-4">
                <button id="generateSummaryBtn" class="bg-light-blue hover:bg-medium-blue text-white font-bold py-2 px-4 rounded-full shadow-md transition duration-300 ease-in-out">
                    <span id="spinnerSummary" class="spinner hidden"></span> Generate Summary
                </button>
            </div>
            <div id="summaryOutput" class="mt-6 p-4 bg-almost-white-blue rounded-md border border-light-blue min-h-[100px] max-h-[300px] overflow-y-auto">
                <p class="text-gray-600 text-center">Summary will appear here.</p>
            </div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const wrapLabel = (label, maxWidth) => {
                if (label.length <= maxWidth) {
                    return label;
                }
                const words = label.split(' ');
                const lines = [];
                let currentLine = '';
                words.forEach(word => {
                    if ((currentLine + word).length > maxWidth) {
                        lines.push(currentLine.trim());
                        currentLine = '';
                    }
                    currentLine += word + ' ';
                });
                lines.push(currentLine.trim());
                return lines;
            };

            const tooltipTitleCallback = (tooltipItems) => {
                const item = tooltipItems[0];
                let label = item.chart.data.labels[item.dataIndex];
                if (Array.isArray(label)) {
                    return label.join(' ');
                }
                return label;
            };

            const brilliantBlues = {
                deep: '#004E89',
                medium: '#0077B6',
                light: '#48CAE4',
                veryLight: '#ADE8F4',
                almostWhite: '#CAF0F8'
            };

            const commonChartOptions = {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        labels: {
                            color: '#374151',
                            font: {
                                size: 14,
                                family: 'Inter'
                            }
                        }
                    },
                    tooltip: {
                        callbacks: {
                            title: tooltipTitleCallback
                        }
                    }
                }
            };
            
            const textTypesCtx = document.getElementById('textTypesChart');
            if(textTypesCtx) {
                new Chart(textTypesCtx, {
                    type: 'bar',
                    data: {
                        labels: ['Poem', 'Informational', 'Philosophical'],
                        datasets: [{
                            label: 'Number of Texts',
                            data: [5, 3, 1],
                            backgroundColor: [brilliantBlues.medium, brilliantBlues.light, brilliantBlues.veryLight],
                            borderColor: [brilliantBlues.deep, brilliantBlues.medium, brilliantBlues.light],
                            borderWidth: 1
                        }]
                    },
                    options: {
                        ...commonChartOptions,
                        scales: {
                            y: {
                                beginAtZero: true,
                                ticks: {
                                    color: '#374151',
                                    stepSize: 1
                                }
                            },
                            x: {
                                ticks: {
                                    color: '#374151'
                                }
                            }
                        },
                        plugins: {
                           ...commonChartOptions.plugins,
                           legend: {
                               display: false
                           }
                        }
                    }
                });
            }

            const assessmentCtx = document.getElementById('assessmentChart');
            if(assessmentCtx) {
                new Chart(assessmentCtx, {
                    type: 'doughnut',
                    data: {
                        labels: ['Performance Tasks', 'Formative Evidence'],
                        datasets: [{
                            label: 'Assessment Methods',
                            data: [4, 5],
                            backgroundColor: [brilliantBlues.deep, brilliantBlues.light],
                            hoverOffset: 4
                        }]
                    },
                    options: {
                        ...commonChartOptions,
                        cutout: '60%'
                    }
                });
            }

            // Gemini API Integration for Discussion Questions
            const questionModal = document.getElementById('questionModal');
            const openQuestionModalBtn = document.getElementById('openQuestionModal');
            const closeQuestionModalBtn = document.getElementById('closeQuestionModal');
            const textSelect = document.getElementById('textSelect');
            const generateQuestionsBtn = document.getElementById('generateQuestionsBtn');
            const questionsOutput = document.getElementById('questionsOutput');
            const spinnerQuestions = document.getElementById('spinnerQuestions');

            // Gemini API Integration for Summarize Text
            const summaryModal = document.getElementById('summaryModal');
            const openSummaryModalBtn = document.getElementById('openSummaryModal');
            const closeSummaryModalBtn = document.getElementById('closeSummaryModal');
            const summaryTextSelect = document.getElementById('summaryTextSelect');
            const generateSummaryBtn = document.getElementById('generateSummaryBtn');
            const summaryOutput = document.getElementById('summaryOutput');
            const spinnerSummary = document.getElementById('spinnerSummary');

            const supplementaryTexts = [
                "Self-Concept", "Herd Behavior", "We Real Cool", "Nothing Gold Can Stay",
                "what love isn't", "Of Revenge", "Healing 'Brick City'", "O Captain! My Captain!", "If"
            ];

            // Populate the dropdowns
            supplementaryTexts.forEach(text => {
                const optionQ = document.createElement('option');
                optionQ.value = text;
                optionQ.textContent = text;
                textSelect.appendChild(optionQ);

                const optionS = document.createElement('option');
                optionS.value = text;
                optionS.textContent = text;
                summaryTextSelect.appendChild(optionS);
            });

            // Open discussion question modal
            openQuestionModalBtn.onclick = () => {
                questionModal.style.display = 'flex';
                questionsOutput.innerHTML = '<p class="text-gray-600 text-center">Questions will appear here.</p>'; // Reset output
            };

            // Close discussion question modal
            closeQuestionModalBtn.onclick = () => {
                questionModal.style.display = 'none';
            };

            // Open summary modal
            openSummaryModalBtn.onclick = () => {
                summaryModal.style.display = 'flex';
                summaryOutput.innerHTML = '<p class="text-gray-600 text-center">Summary will appear here.</p>'; // Reset output
            };

            // Close summary modal
            closeSummaryModalBtn.onclick = () => {
                summaryModal.style.display = 'none';
            };

            // Close modals when clicking outside
            window.onclick = (event) => {
                if (event.target == questionModal) {
                    questionModal.style.display = 'none';
                }
                if (event.target == summaryModal) {
                    summaryModal.style.display = 'none';
                }
            };

            // Function to make Gemini API call with exponential backoff
            async function callGeminiAPI(prompt, outputElement, spinnerElement, buttonElement) {
                spinnerElement.classList.remove('hidden');
                buttonElement.disabled = true;
                outputElement.innerHTML = '<p class="text-gray-600 text-center">Generating...</p>';

                let chatHistory = [];
                chatHistory.push({ role: "user", parts: [{ text: prompt }] });
                const payload = { contents: chatHistory };
                const apiKey = "";
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;

                let retryCount = 0;
                const maxRetries = 5;
                const baseDelay = 1000; // 1 second

                while (retryCount < maxRetries) {
                    try {
                        const response = await fetch(apiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });

                        if (response.status === 429) { // Too Many Requests
                            const delay = baseDelay * Math.pow(2, retryCount);
                            retryCount++;
                            await new Promise(resolve => setTimeout(resolve, delay));
                            continue; // Retry the request
                        }

                        if (!response.ok) {
                            throw new Error(`HTTP error! status: ${response.status}`);
                        }

                        const result = await response.json();
                        if (result.candidates && result.candidates.length > 0 &&
                            result.candidates[0].content && result.candidates[0].content.parts &&
                            result.candidates[0].content.parts.length > 0) {
                            const text = result.candidates[0].content.parts[0].text;
                            outputElement.innerHTML = `<div class="prose max-w-none">${text.replace(/\n/g, '<br>')}</div>`;
                        } else {
                            outputElement.innerHTML = '<p class="text-red-500 text-center">Could not generate content. Please try again.</p>';
                        }
                        break; // Exit loop on success
                    } catch (error) {
                        console.error('Error during API call:', error);
                        outputElement.innerHTML = `<p class="text-red-500 text-center">Error: ${error.message}. Please try again.</p>`;
                        break; // Exit loop on error
                    } finally {
                        spinnerElement.classList.add('hidden');
                        buttonElement.disabled = false;
                    }
                }
            }

            // Generate Questions via Gemini API
            generateQuestionsBtn.onclick = async () => {
                const selectedText = textSelect.value;
                if (!selectedText) {
                    questionsOutput.innerHTML = '<p class="text-red-500 text-center">Please select a text.</p>';
                    return;
                }
                const prompt = `Generate 3-5 discussion questions for an 8th-grade ELA class about the text '${selectedText}' focusing on themes of identity, loyalty, socioeconomic conflict, choice, and growth, as they relate to S.E. Hinton's The Outsiders. Format as a numbered list.`;
                await callGeminiAPI(prompt, questionsOutput, spinnerQuestions, generateQuestionsBtn);
            };

            // Generate Summary via Gemini API
            generateSummaryBtn.onclick = async () => {
                const selectedText = summaryTextSelect.value;
                if (!selectedText) {
                    summaryOutput.innerHTML = '<p class="text-red-500 text-center">Please select a text.</p>';
                    return;
                }
                const prompt = `Provide a concise summary of the text '${selectedText}' for an 8th-grade ELA audience, highlighting its main idea and connection to themes of identity, loyalty, and conflict as explored in S.E. Hinton's The Outsiders.`;
                await callGeminiAPI(prompt, summaryOutput, spinnerSummary, generateSummaryBtn);
            };
        });
    </script>
</body>
</html>
