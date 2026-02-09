import React, { useState } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { 
  ChevronDown, 
  ChevronRight, 
  Calendar, 
  Clock, 
  Target, 
  BookOpen, 
  Code, 
  Rocket, 
  Shield, 
  Wrench,
  CheckCircle2,
  AlertTriangle,
  Lightbulb,
  Users,
  Briefcase,
  GraduationCap,
  Layers,
  Database,
  Bot,
  Cloud,
  FileCode,
  Zap,
  ArrowRight,
  Star
} from 'lucide-react';

const roadmapData = {
  months: [
    {
      id: 1,
      title: "Month 1",
      subtitle: "Foundations & GenAI Basics & RAGs",
      color: "from-blue-500 to-cyan-500",
      bgColor: "bg-blue-50",
      borderColor: "border-blue-200",
      icon: BookOpen,
      weeks: [
        {
          id: 1,
          title: "Week 1: Python Setup & Core Programming",
          topics: [
            "Python Installation & Environment Setup",
            "Explore IDEs: VS Code, Jupyter, Colab",
            "Jupyter Notebook Basics",
            "Python Basics: Syntax, Variables, Strings, Input/Output",
            "Loops, Functions, Conditional Statements",
            "Python Libraries: Pandas, NumPy, Seaborn, Plotly",
            "Data Structures: Lists, Tuples, Dictionaries, Sets"
          ]
        },
        {
          id: 2,
          title: "Week 2: Pandas Deep Dive & OOPs",
          topics: [
            "DataFrames, Series, Indexing, Selection",
            "Data Input/Output & Cleaning Techniques",
            "Handling Missing Data",
            "Data Visualization: Matplotlib, Seaborn, Plotly",
            "NumPy Arrays, Broadcasting, Indexing",
            "OOPs: Classes, Objects, Constructors",
            "Inheritance, Polymorphism, Encapsulation, Abstraction",
            "GenAI Prerequisites: Virtual Environments, Anaconda"
          ]
        },
        {
          id: 3,
          title: "Week 3: RAG Foundations",
          topics: [
            "LLM APIs (OpenAI, Anthropic, Gemini)",
            "Prompt Engineering (structured outputs, JSON mode)",
            "Pydantic schema, ReAct, few-shot prompting",
            "Vector DBs (pgvector, Qdrant, embeddings)",
            "Metadata filters in Vector DBs",
            "Rerankers (Cohere, Jina)"
          ]
        },
        {
          id: 4,
          title: "Week 4: Building RAG Systems",
          topics: [
            "RAG Pipeline Architecture",
            "Document Ingestion & Chunking",
            "Metadata Filtering in Vector DBs",
            "RAG on PDFs (Resumes, Policy Docs)",
            "Enhancing RAG with Rerankers"
          ]
        }
      ],
      project: {
        title: "Mini-Project",
        description: "Build a Q&A chatbot using OpenAI API with JSON outputs"
      }
    },
    {
      id: 2,
      title: "Month 2",
      subtitle: "Building AI Agents (Beginner to Advanced)",
      color: "from-purple-500 to-pink-500",
      bgColor: "bg-purple-50",
      borderColor: "border-purple-200",
      icon: Bot,
      weeks: [
        {
          id: 5,
          title: "Week 5: Introduction to Agentic AI",
          topics: [
            "Agentic AI Concepts & Real-World Use Cases",
            "LangChain Basics (Tools, Chains, Memory)",
            "LangChain with Groq / Ollama",
            "Semantic Memory vs Working Memory (scratchpad)"
          ],
          miniProject: "Agent that fetches Weather + News APIs"
        },
        {
          id: 6,
          title: "Week 6: LangGraph Fundamentals",
          topics: [
            "Introduction to LangGraph & Workflows",
            "Creating AI Agents with LangGraph",
            "LangGraph Debugging Tools",
            "Multi-Agent Communication Basics"
          ],
          miniProject: "Multi-Agent Workflow Demo"
        },
        {
          id: 7,
          title: "Week 7: LangGraph Advanced & RAG Agents",
          topics: [
            "LangGraph Workflows (Part 2)",
            "RAG Agentic Workflows",
            "LangGraph Deployment on Hugging Face",
            "Real-Time Applications with LangGraph"
          ]
        },
        {
          id: 8,
          title: "Week 8: Agentic Frameworks",
          topics: [
            "Introduction to CrewAI",
            "Creating Agents & Defining Roles",
            "Building Multi-Agent Workflows",
            "MCP Overview & Use Case",
            "Introduction to Agno (setup + integration)"
          ]
        }
      ],
      projects: [
        "RAG system on PDFs (resume Q&A or policy docs)",
        "Agent with weather + news APIs, retries & structured logs",
        "Multi-Agent Workflow with CrewAI"
      ]
    },
    {
      id: 3,
      title: "Month 3",
      subtitle: "Safety, Evals & Deployment (MLOps)",
      color: "from-emerald-500 to-teal-500",
      bgColor: "bg-emerald-50",
      borderColor: "border-emerald-200",
      icon: Shield,
      weeks: [
        {
          id: 9,
          title: "Week 9: Safety, Guardrails & Evaluation",
          topics: [
            "Evals: Ragas, TruLens, Phoenix",
            "Accuracy, groundedness, faithfulness metrics",
            "Guardrails: NeMo Guardrails, Guardrails AI",
            "Schema enforcement, injection defense",
            "Logging & Monitoring Agentic AI systems"
          ],
          miniProject: "Agentic Research Assistant (web search + citations + guardrails)"
        },
        {
          id: 10,
          title: "Week 10: Deployment & Capstone",
          topics: [
            "Serving: Ollama / vLLM, expose as API",
            "Dockerize an AI Agent",
            "Cloud Platforms: AWS, GCP, Azure basics",
            "Cloud Deployment Strategies",
            "Serverless Functions, Monitoring & Logging"
          ]
        }
      ],
      capstoneProjects: [
        "RAG with reranking + Phoenix eval dashboard",
        "Agentic Research Assistant with guardrails for PII",
        "AI Copilot: Upload docs → agent answers + summarizes + stores memory"
      ],
      projectWeeks: "2 WEEKS dedicated for Projects"
    }
  ],
  tools: [
    { name: "Python", icon: "🐍" },
    { name: "OOPs", icon: "📦" },
    { name: "Pandas", icon: "🐼" },
    { name: "SQL", icon: "🗃️" },
    { name: "LLM APIs", icon: "🔌" },
    { name: "Prompt Engineering", icon: "✍️" },
    { name: "RAGs", icon: "📚" },
    { name: "Vector DBs", icon: "🔢" },
    { name: "MCP", icon: "🔗" },
    { name: "LangChain", icon: "⛓️" },
    { name: "LangGraph", icon: "📊" },
    { name: "Agno", icon: "🤖" },
    { name: "MLOps", icon: "🚀" },
    { name: "Multi-Agent Systems", icon: "👥" }
  ],
  targetAudience: [
    "Non-IT professionals with 5-25 years experience",
    "Backgrounds: BPO, sales, operations, telecom, finance, HR, entrepreneurs",
    "Those who feel stuck and want to move into AI/GenAI",
    "Those who already know Python basics"
  ],
  challenges: [
    {
      title: "Time Crunch",
      description: "3 months is very short → requires laser focus (no distraction into unrelated ML/DL)"
    },
    {
      title: "Depth vs Breadth",
      description: "You'll build prototypes, not production-grade systems. That's okay for transition."
    }
  ]
};

const WeekCard = ({ week, monthColor }) => {
  const [isExpanded, setIsExpanded] = useState(false);
  
  return (
    <motion.div 
      className="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden"
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.3 }}
    >
      <button
        onClick={() => setIsExpanded(!isExpanded)}
        className="w-full p-4 flex items-center justify-between hover:bg-gray-50 transition-colors"
      >
        <div className="flex items-center gap-3">
          <div className={`w-8 h-8 rounded-full bg-gradient-to-r ${monthColor} flex items-center justify-center text-white text-sm font-bold`}>
            {week.id}
          </div>
          <span className="font-medium text-gray-800 text-left">{week.title}</span>
        </div>
        <motion.div
          animate={{ rotate: isExpanded ? 180 : 0 }}
          transition={{ duration: 0.2 }}
        >
          <ChevronDown className="w-5 h-5 text-gray-400" />
        </motion.div>
      </button>
      
      <AnimatePresence>
        {isExpanded && (
          <motion.div
            initial={{ height: 0, opacity: 0 }}
            animate={{ height: "auto", opacity: 1 }}
            exit={{ height: 0, opacity: 0 }}
            transition={{ duration: 0.3 }}
            className="overflow-hidden"
          >
            <div className="px-4 pb-4 pt-2 border-t border-gray-100">
              <ul className="space-y-2">
                {week.topics.map((topic, idx) => (
                  <li key={idx} className="flex items-start gap-2 text-sm text-gray-600">
                    <CheckCircle2 className="w-4 h-4 text-green-500 mt-0.5 flex-shrink-0" />
                    <span>{topic}</span>
                  </li>
                ))}
              </ul>
              {week.miniProject && (
                <div className="mt-4 p-3 bg-amber-50 rounded-lg border border-amber-200">
                  <div className="flex items-center gap-2 text-amber-700 font-medium text-sm">
                    <Rocket className="w-4 h-4" />
                    Mini-Project: {week.miniProject}
                  </div>
                </div>
              )}
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </motion.div>
  );
};

const MonthCard = ({ month, isActive, onClick }) => {
  const Icon = month.icon;
  
  return (
    <motion.button
      onClick={onClick}
      className={`w-full p-4 rounded-2xl border-2 transition-all ${
        isActive 
          ? `${month.bgColor} ${month.borderColor} shadow-lg` 
          : 'bg-white border-gray-200 hover:border-gray-300'
      }`}
      whileHover={{ scale: 1.02 }}
      whileTap={{ scale: 0.98 }}
    >
      <div className="flex items-center gap-4">
        <div className={`w-12 h-12 rounded-xl bg-gradient-to-r ${month.color} flex items-center justify-center`}>
          <Icon className="w-6 h-6 text-white" />
        </div>
        <div className="text-left">
          <h3 className="font-bold text-gray-800">{month.title}</h3>
          <p className="text-sm text-gray-500">{month.subtitle}</p>
        </div>
        <ChevronRight className={`w-5 h-5 ml-auto transition-transform ${isActive ? 'rotate-90' : ''} text-gray-400`} />
      </div>
    </motion.button>
  );
};

const PrototypeVsProduction = () => {
  const [activeTab, setActiveTab] = useState('prototype');
  
  return (
    <div className="bg-white rounded-2xl shadow-lg border border-gray-100 overflow-hidden">
      <div className="flex border-b border-gray-100">
        <button
          onClick={() => setActiveTab('prototype')}
          className={`flex-1 p-4 font-medium transition-colors ${
            activeTab === 'prototype' 
              ? 'bg-blue-50 text-blue-600 border-b-2 border-blue-500' 
              : 'text-gray-500 hover:bg-gray-50'
          }`}
        >
          🧪 Prototype System
        </button>
        <button
          onClick={() => setActiveTab('production')}
          className={`flex-1 p-4 font-medium transition-colors ${
            activeTab === 'production' 
              ? 'bg-emerald-50 text-emerald-600 border-b-2 border-emerald-500' 
              : 'text-gray-500 hover:bg-gray-50'
          }`}
        >
          🏭 Production-Grade
        </button>
      </div>
      
      <AnimatePresence mode="wait">
        {activeTab === 'prototype' ? (
          <motion.div
            key="prototype"
            initial={{ opacity: 0, x: -20 }}
            animate={{ opacity: 1, x: 0 }}
            exit={{ opacity: 0, x: 20 }}
            className="p-6"
          >
            <div className="flex items-center gap-2 mb-4">
              <Target className="w-5 h-5 text-blue-500" />
              <span className="font-semibold text-gray-800">Goal: Proof of Concept (PoC)</span>
            </div>
            <p className="text-gray-600 mb-4">Show that an idea works and demonstrate your skills to recruiters.</p>
            <div className="space-y-3">
              <div className="flex items-start gap-2 text-sm">
                <CheckCircle2 className="w-4 h-4 text-green-500 mt-0.5" />
                <span>Chatbot that answers from PDF documents</span>
              </div>
              <div className="flex items-start gap-2 text-sm">
                <CheckCircle2 className="w-4 h-4 text-green-500 mt-0.5" />
                <span>Agent that fetches news & weather using APIs</span>
              </div>
              <div className="flex items-start gap-2 text-sm">
                <AlertTriangle className="w-4 h-4 text-amber-500 mt-0.5" />
                <span>Works for demos, not thousands of users</span>
              </div>
              <div className="flex items-start gap-2 text-sm">
                <AlertTriangle className="w-4 h-4 text-amber-500 mt-0.5" />
                <span>Minimal error handling</span>
              </div>
            </div>
            <div className="mt-4 p-3 bg-blue-50 rounded-lg">
              <p className="text-blue-700 text-sm font-medium">✅ Good enough to show recruiters your skills!</p>
            </div>
          </motion.div>
        ) : (
          <motion.div
            key="production"
            initial={{ opacity: 0, x: 20 }}
            animate={{ opacity: 1, x: 0 }}
            exit={{ opacity: 0, x: -20 }}
            className="p-6"
          >
            <div className="flex items-center gap-2 mb-4">
              <Target className="w-5 h-5 text-emerald-500" />
              <span className="font-semibold text-gray-800">Goal: Reliable, Secure, Scalable</span>
            </div>
            <p className="text-gray-600 mb-4">Systems that serve real customers in enterprise environments.</p>
            <div className="space-y-3">
              <div className="flex items-start gap-2 text-sm">
                <CheckCircle2 className="w-4 h-4 text-emerald-500 mt-0.5" />
                <span>Scalable (runs on GPUs with autoscaling)</span>
              </div>
              <div className="flex items-start gap-2 text-sm">
                <CheckCircle2 className="w-4 h-4 text-emerald-500 mt-0.5" />
                <span>Secure (prompt injection defenses, PII redaction)</span>
              </div>
              <div className="flex items-start gap-2 text-sm">
                <CheckCircle2 className="w-4 h-4 text-emerald-500 mt-0.5" />
                <span>Monitored (evals dashboards, latency, cost tracking)</span>
              </div>
              <div className="flex items-start gap-2 text-sm">
                <CheckCircle2 className="w-4 h-4 text-emerald-500 mt-0.5" />
                <span>CI/CD pipelines with unit tests</span>
              </div>
            </div>
            <div className="mt-4 p-3 bg-emerald-50 rounded-lg">
              <p className="text-emerald-700 text-sm font-medium">✅ Ready for real customers inside a company!</p>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
};

export default function RoadmapDashboard() {
  const [activeMonth, setActiveMonth] = useState(1);
  const [showAllTools, setShowAllTools] = useState(false);
  
  const currentMonth = roadmapData.months.find(m => m.id === activeMonth);
  
  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-50 via-blue-50 to-purple-50 p-4 md:p-8">
      <div className="max-w-6xl mx-auto">
        {/* Header */}
        <motion.div 
          className="text-center mb-8"
          initial={{ opacity: 0, y: -20 }}
          animate={{ opacity: 1, y: 0 }}
        >
          <div className="inline-flex items-center gap-2 bg-gradient-to-r from-blue-600 to-purple-600 text-white px-4 py-2 rounded-full text-sm font-medium mb-4">
            <Calendar className="w-4 h-4" />
            3-Month Career Transition
          </div>
          <h1 className="text-3xl md:text-4xl font-bold bg-gradient-to-r from-gray-800 via-blue-700 to-purple-700 bg-clip-text text-transparent mb-2">
            Agentic AI Developer Roadmap
          </h1>
          <p className="text-gray-600 flex items-center justify-center gap-2">
            <Clock className="w-4 h-4" />
            3–4 hrs/day consistently, weekends included
          </p>
        </motion.div>
        
        {/* Target Audience */}
        <motion.div 
          className="bg-white rounded-2xl shadow-lg border border-gray-100 p-6 mb-6"
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.1 }}
        >
          <div className="flex items-center gap-2 mb-4">
            <Users className="w-5 h-5 text-blue-500" />
            <h2 className="font-bold text-gray-800">Who Is This For?</h2>
            <span className="text-xs bg-blue-100 text-blue-600 px-2 py-1 rounded-full">Working Professionals</span>
          </div>
          <div className="grid md:grid-cols-2 gap-3">
            {roadmapData.targetAudience.map((item, idx) => (
              <div key={idx} className="flex items-start gap-2 text-sm text-gray-600">
                <Briefcase className="w-4 h-4 text-blue-500 mt-0.5 flex-shrink-0" />
                <span>{item}</span>
              </div>
            ))}
          </div>
        </motion.div>
        
        {/* Goal Section */}
        <motion.div 
          className="bg-gradient-to-r from-emerald-500 to-teal-500 rounded-2xl shadow-lg p-6 mb-6 text-white"
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.2 }}
        >
          <div className="flex items-center gap-2 mb-4">
            <GraduationCap className="w-6 h-6" />
            <h2 className="font-bold text-lg">Goal: Job-Ready in 3 Months</h2>
          </div>
          <div className="grid md:grid-cols-3 gap-4">
            <div className="bg-white/20 backdrop-blur rounded-xl p-4">
              <Database className="w-8 h-8 mb-2" />
              <p className="text-sm font-medium">Build RAG systems with vector DBs</p>
            </div>
            <div className="bg-white/20 backdrop-blur rounded-xl p-4">
              <Bot className="w-8 h-8 mb-2" />
              <p className="text-sm font-medium">Create agents with LangGraph / CrewAI</p>
            </div>
            <div className="bg-white/20 backdrop-blur rounded-xl p-4">
              <Shield className="w-8 h-8 mb-2" />
              <p className="text-sm font-medium">Understand safety & guardrails</p>
            </div>
          </div>
          <div className="mt-4 flex items-center gap-2 text-sm">
            <ArrowRight className="w-4 h-4" />
            <span>Target Roles: Entry-level AI Engineer / Agentic AI Engineer / LLM Application Developer</span>
          </div>
        </motion.div>
        
        {/* Month Navigation */}
        <motion.div 
          className="grid md:grid-cols-3 gap-4 mb-6"
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.3 }}
        >
          {roadmapData.months.map(month => (
            <MonthCard 
              key={month.id}
              month={month}
              isActive={activeMonth === month.id}
              onClick={() => setActiveMonth(month.id)}
            />
          ))}
        </motion.div>
        
        {/* Active Month Content */}
        <AnimatePresence mode="wait">
          <motion.div
            key={activeMonth}
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -20 }}
            transition={{ duration: 0.3 }}
            className={`${currentMonth.bgColor} rounded-2xl p-6 mb-6 border ${currentMonth.borderColor}`}
          >
            <div className="flex items-center gap-3 mb-6">
              <div className={`w-12 h-12 rounded-xl bg-gradient-to-r ${currentMonth.color} flex items-center justify-center`}>
                <currentMonth.icon className="w-6 h-6 text-white" />
              </div>
              <div>
                <h2 className="font-bold text-xl text-gray-800">{currentMonth.title}: {currentMonth.subtitle}</h2>
                {currentMonth.projectWeeks && (
                  <p className="text-sm text-gray-600 flex items-center gap-1 mt-1">
                    <Star className="w-4 h-4 text-amber-500" />
                    {currentMonth.projectWeeks}
                  </p>
                )}
              </div>
            </div>
            
            <div className="space-y-3">
              {currentMonth.weeks.map(week => (
                <WeekCard key={week.id} week={week} monthColor={currentMonth.color} />
              ))}
            </div>
            
            {/* Projects Section */}
            {(currentMonth.project || currentMonth.projects || currentMonth.capstoneProjects) && (
              <div className="mt-6 bg-white rounded-xl p-5 border border-gray-200">
                <div className="flex items-center gap-2 mb-4">
                  <Rocket className="w-5 h-5 text-amber-500" />
                  <h3 className="font-bold text-gray-800">
                    {currentMonth.capstoneProjects ? 'Capstone Projects (Choose Any One)' : 'Projects'}
                  </h3>
                </div>
                
                {currentMonth.project && (
                  <div className="p-4 bg-amber-50 rounded-lg border border-amber-200">
                    <p className="font-medium text-amber-800">{currentMonth.project.title}</p>
                    <p className="text-sm text-amber-700">{currentMonth.project.description}</p>
                  </div>
                )}
                
                {currentMonth.projects && (
                  <div className="space-y-2">
                    {currentMonth.projects.map((project, idx) => (
                      <div key={idx} className="flex items-start gap-2 p-3 bg-amber-50 rounded-lg border border-amber-200">
                        <span className="w-6 h-6 rounded-full bg-amber-500 text-white text-sm flex items-center justify-center flex-shrink-0">
                          {idx + 1}
                        </span>
                        <span className="text-amber-800">{project}</span>
                      </div>
                    ))}
                  </div>
                )}
                
                {currentMonth.capstoneProjects && (
                  <div className="space-y-2">
                    {currentMonth.capstoneProjects.map((project, idx) => (
                      <div key={idx} className="flex items-start gap-2 p-3 bg-gradient-to-r from-amber-50 to-orange-50 rounded-lg border border-amber-200">
                        <span className="w-6 h-6 rounded-full bg-gradient-to-r from-amber-500 to-orange-500 text-white text-sm flex items-center justify-center flex-shrink-0">
                          {idx + 1}
                        </span>
                        <span className="text-amber-800">{project}</span>
                      </div>
                    ))}
                  </div>
                )}
              </div>
            )}
          </motion.div>
        </AnimatePresence>
        
        {/* Tools You Will Know */}
        <motion.div 
          className="bg-white rounded-2xl shadow-lg border border-gray-100 p-6 mb-6"
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.4 }}
        >
          <div className="flex items-center gap-2 mb-4">
            <Wrench className="w-5 h-5 text-purple-500" />
            <h2 className="font-bold text-gray-800">Tools You Will Master</h2>
          </div>
          <div className="flex flex-wrap gap-2">
            {roadmapData.tools.slice(0, showAllTools ? undefined : 8).map((tool, idx) => (
              <motion.span 
                key={idx}
                className="px-3 py-2 bg-gradient-to-r from-gray-50 to-gray-100 rounded-lg text-sm font-medium text-gray-700 border border-gray-200 flex items-center gap-2"
                initial={{ opacity: 0, scale: 0.8 }}
                animate={{ opacity: 1, scale: 1 }}
                transition={{ delay: idx * 0.05 }}
              >
                <span>{tool.icon}</span>
                {tool.name}
              </motion.span>
            ))}
            {!showAllTools && roadmapData.tools.length > 8 && (
              <button
                onClick={() => setShowAllTools(true)}
                className="px-3 py-2 bg-purple-100 text-purple-600 rounded-lg text-sm font-medium hover:bg-purple-200 transition-colors"
              >
                +{roadmapData.tools.length - 8} more
              </button>
            )}
          </div>
        </motion.div>
        
        {/* Challenges */}
        <motion.div 
          className="bg-gradient-to-r from-amber-50 to-orange-50 rounded-2xl border border-amber-200 p-6 mb-6"
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.5 }}
        >
          <div className="flex items-center gap-2 mb-4">
            <AlertTriangle className="w-5 h-5 text-amber-500" />
            <h2 className="font-bold text-gray-800">Challenges You Will Face</h2>
          </div>
          <div className="grid md:grid-cols-2 gap-4">
            {roadmapData.challenges.map((challenge, idx) => (
              <div key={idx} className="bg-white rounded-xl p-4 border border-amber-200">
                <h3 className="font-semibold text-amber-800 mb-2">{challenge.title}</h3>
                <p className="text-sm text-gray-600">{challenge.description}</p>
              </div>
            ))}
          </div>
        </motion.div>
        
        {/* Prototype vs Production */}
        <motion.div
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.6 }}
          className="mb-6"
        >
          <div className="flex items-center gap-2 mb-4">
            <Lightbulb className="w-5 h-5 text-yellow-500" />
            <h2 className="font-bold text-gray-800">Understanding the Difference</h2>
          </div>
          <PrototypeVsProduction />
        </motion.div>
        
        {/* Solution / Next Steps */}
        <motion.div 
          className="bg-gradient-to-r from-blue-600 via-purple-600 to-pink-600 rounded-2xl p-6 text-white"
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: 0.7 }}
        >
          <div className="flex items-center gap-2 mb-4">
            <Zap className="w-6 h-6" />
            <h2 className="font-bold text-lg">Beyond This Roadmap: Future Learning</h2>
          </div>
          <p className="text-white/90 mb-4">After mastering these skills, consider deepening your knowledge with:</p>
          <div className="flex flex-wrap gap-2">
            {['SQL', 'Statistics', 'Machine Learning', 'Deep Learning', 'NLP', 'Computer Vision'].map((item, idx) => (
              <span key={idx} className="px-3 py-2 bg-white/20 backdrop-blur rounded-lg text-sm font-medium">
                {item}
              </span>
            ))}
          </div>
        </motion.div>
        
        {/* Disclaimer */}
        <motion.p 
          className="text-center text-sm text-gray-500 mt-6"
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          transition={{ delay: 0.8 }}
        >
          ⚠️ Disclaimer: This roadmap is application-focused, not deep theoretical ML.
        </motion.p>
      </div>
    </div>
  );
}



Azure AI Learning Path
├── Azure Fundamentals
│   ├── Cloud Concepts
│   │   ├── Public, Private, Hybrid Cloud
│   │   ├── CapEx vs OpEx
│   │   ├── IaaS, PaaS, SaaS
│   │   └── Azure Regions, Availability Zones, Resource Groups
│   ├── Azure Portal, CLI, PowerShell, Cloud Shell
│   ├── Azure Resource Manager (ARM)
│   └── Subscriptions, Management Groups, Billing
├── Identity and Access Management (Microsoft Entra ID / Azure AD)
│   ├── Core Concepts
│   │   ├── Tenants, Domains
│   │   ├── Users, Guests, B2B/B2C
│   │   └── Groups (Security, Microsoft 365)
│   ├── Authentication
│   │   ├── Passwordless, MFA
│   │   ├── SSO, Federation
│   │   └── Conditional Access Policies
│   ├── Authorization
│   │   ├── RBAC (Built-in Roles, Custom Roles)
│   │   ├── PIM (Privileged Identity Management)
│   │   └── Administrative Units
│   ├── Identity Protection
│   │   ├── Risk Detection
│   │   └── Identity Governance (Entitlement Management, Access Reviews)
│   └── Hybrid Identity
│       ├── Entra Connect Sync
│       └── Pass-through Authentication
├── Networking
│   ├── Virtual Network (VNet)
│   │   ├── Address Spaces, Peering (VNet Peering, Global Peering)
│   │   ├── DNS Resolution
│   │   └── Service Endpoints
│   ├── Subnets
│   │   ├── Subnet Delegation
│   │   └── Address Allocation
│   ├── Network Security
│   │   ├── Network Security Groups (NSG)
│   │   ├── Application Security Groups (ASG)
│   │   ├── DDoS Protection
│   │   └── Azure Firewall
│   ├── Connectivity
│   │   ├── VPN Gateway (Site-to-Site, Point-to-Site)
│   │   ├── ExpressRoute
│   │   └── Virtual WAN
│   ├── Load Balancing
│   │   ├── Azure Load Balancer
│   │   ├── Application Gateway
│   │   └── Azure Front Door
│   └── Private Access
│       ├── Private Link
│       └── Private Endpoint
├── Compute
│   ├── Azure Virtual Machines
│   │   ├── VM Sizes, Series (General, Compute-Optimized, etc.)
│   │   ├── Disks (Managed, Ultra, Premium SSD)
│   │   ├── Availability Sets, Zones, Scale Sets
│   │   ├── Extensions, Custom Script
│   │   └── Proximity Placement Groups
│   └── Azure Kubernetes Service (AKS)
│       ├── Clusters
│       │   ├── Cluster Architecture (Control Plane, Nodes)
│       │   ├── Upgrades, Scaling
│       │   └── AKS Add-ons
│       ├── Node Pools
│       │   ├── System vs User Pools
│       │   ├── Spot, GPU, Burst
│       │   └── Auto-scaling
│       ├── Networking in AKS
│       │   ├── Azure CNI, Kubenet
│       │   └── Ingress, Load Balancer
│       ├── Storage in AKS
│       │   ├── Persistent Volumes (Azure Disk, Azure Files)
│       │   └── CSI Drivers
│       └── Security & Governance
│           ├── Azure Policy for AKS
│           ├── RBAC, Network Policy
│           └── Pod Identity
├── Storage
│   ├── Azure Blob Storage (Hot, Cool, Archive)
│   ├── Azure Files
│   ├── Azure Disk Storage
│   ├── Azure Table/Queue Storage
│   └── Data Lake Storage Gen2
├── Data & AI Services
│   ├── Azure Data Factory
│   │   ├── Pipelines, Triggers
│   │   ├── Integration Runtimes
│   │   └── Mapping Data Flows
│   ├── Azure Databricks
│   │   ├── Workspaces, Clusters
│   │   ├── Notebooks, Jobs
│   │   └── Delta Lake
│   ├── Azure Synapse Analytics
│   └── Azure Cosmos DB
│       ├── APIs (Core SQL, MongoDB, Cassandra, etc.)
│       ├── Partitioning, RU/s
│       └── Multi-region Replication
├── Generative AI
│   ├── Azure OpenAI Service
│   │   ├── Models (GPT-4o, GPT-4 Turbo, Embeddings)
│   │   ├── Deployments, Quotas
│   │   ├── Content Filtering
│   │   └── Fine-tuning (Supervised, Assistants API)
│   ├── Prompt Engineering
│   │   ├── Best Practices
│   │   ├── Chain-of-Thought, Few-Shot
│   │   └── Role Prompting
│   ├── Retrieval-Augmented Generation (RAG)
│   │   ├── Vector Search (Azure AI Search)
│   │   ├── Chunking Strategies
│   │   └── Hybrid Search
│   ├── Azure AI Studio
│   │   ├── Hub, Projects
│   │   ├── Model Catalog
│   │   └── Playground
│   ├── Azure Machine Learning
│   │   ├── Workspaces, Compute
│   │   ├── Designer (Low-Code)
│   │   ├── Automated ML
│   │   └── Responsible AI
│   └── Agents & Tools
│       ├── Semantic Kernel
│       └── Copilot Studio
├── Infrastructure as Code (Terraform on Azure)
│   ├── Terraform Basics
│   │   ├── Configuration Files (main.tf, variables.tf)
│   │   ├── State Management (Remote Backend)
│   │   └── Modules
│   ├── Azure Provider
│   │   ├── Authentication (CLI, SPN)
│   │   └── Resource Blocks
│   ├── Provisioning Key Resources
│   │   ├── Resource Groups, VNets, Subnets
│   │   ├── AKS Clusters
│   │   ├── VMs, Storage
│   │   ├── Entra ID Resources
│   │   └── AI Services (OpenAI, Cognitive)
│   ├── Advanced Patterns
│   │   ├── Loops, Conditionals
│   │   ├── Workspaces
│   │   └── Integration with Azure DevOps/Pipelines
│   └── Best Practices
│       ├── Naming Conventions
│       ├── Security (Secrets Management)
│       └── Drift Detection
├── Security, Monitoring & Governance
│   ├── Microsoft Defender for Cloud
│   ├── Azure Monitor, Log Analytics
│   ├── Azure Policy
│   ├── Azure Blueprints
│   └── Cost Management