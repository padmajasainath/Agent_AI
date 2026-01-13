# Quick Start Guide

## 🎯 Your First 5 Minutes

### 1. **Verify Your Setup**
```bash
# Navigate to the project directory
cd "warmup-excercise"

# Check Python version (should be 3.8+)
python --version

# Install required packages
pip install pandas numpy
```

### 2. **Open Exercise 1**
- Open `exercises/exercise_1.py` in VS Code
- Read the problem description at the top of the file

### 3. **Start Using Copilot Inline**
- Position your cursor after the first `TODO` comment in `load_transaction_data()`
- Press `Ctrl+I` to open Copilot Inline
- You'll see a suggestion like:
  ```python
  return pd.read_csv(filepath)
  ```
- Press `Tab` to accept or `Escape` to reject
- Continue through each function

---

## 📚 Exercise-by-Exercise Guide

### **Exercise 1: Data Cleaning (15 min)** ⭐
- **What you'll learn:** Pandas basics, how Copilot accelerates simple tasks
- **Copilot mode:** Inline (Ctrl+I)
- **Key tip:** Accept full function suggestions rather than building line-by-line
- **Next step:** Run `python exercises/exercise_1.py` to verify your solution

### **Exercise 2: Data Transformation (20 min)** ⭐⭐
- **What you'll learn:** Complex aggregations, groupby operations, feature engineering
- **Copilot mode:** Inline (Ctrl+I)
- **Key tip:** Use type hints and docstrings for better suggestions
- **Next step:** Compare your results with `solutions/solution_2.py`

### **Exercise 3: Time Series Analysis (25 min)** ⭐⭐⭐
- **What you'll learn:** How Chat mode helps with complex problem-solving
- **Copilot mode:** Chat (Ctrl+Shift+I)
- **Key tip:** Be specific in your questions:
  - ❌ "How do I detect anomalies?"
  - ✅ "How do I detect anomalies in time series data using Z-score in pandas?"
- **Questions to ask:**
  1. "How do I implement Z-score based anomaly detection in pandas?"
  2. "Explain the IQR method for anomaly detection and write a pandas implementation"
  3. "Show me how to use sklearn's IsolationForest for time series anomaly detection"
  4. "How do I create a summary report comparing multiple anomaly detection methods?"
  5. "Show me how to visualize time series anomalies using matplotlib or plotly"

### **Exercise 4: Pipeline Architecture (30 min)** ⭐⭐⭐
- **What you'll learn:** How to use Planning mode for complex system design
- **Copilot mode:** Planning (Copilot Chat with multi-step thinking)
- **Key tip:** Start broad, then narrow down
- **Questions to ask:**
  1. "Plan a data pipeline architecture for this scenario" (paste problem context)
  2. "Break down this project into implementation phases"
  3. "Design the data schema for our warehouse"
  4. "Create a detailed implementation roadmap"

### **Exercise 5: End-to-End ETL System (40 min)** ⭐⭐⭐⭐
- **What you'll learn:** How Agent mode orchestrates multi-component systems
- **Copilot mode:** Agent (multi-turn Chat with @workspace)
- **Key tip:** Let the agent break down complexity
- **Workflow:**
  1. Open `exercises/exercise_5.py`
  2. Open Copilot Chat
  3. Ask: "@workspace Design the complete ETL system architecture..."
  4. Follow agent suggestions to implement components

---

## 💡 Pro Tips for Each Mode

### Inline Mode (Exercises 1-2)
| Do ✅ | Don't ❌ |
|------|---------|
| Accept full function suggestions | Build code line-by-line |
| Use clear function names and docstrings | Use vague variable names |
| Let Copilot complete complex logic | Second-guess every suggestion |
| Run tests after each function | Accept without verification |

### Chat Mode (Exercise 3)
| Do ✅ | Don't ❌ |
|------|---------|
| Be specific about requirements | Ask generic questions |
| Provide data shape/format info | Assume Copilot knows your data |
| Ask follow-up questions | Accept the first answer blindly |
| Request explanations | Just copy-paste code |

### Planning Mode (Exercise 4)
| Do ✅ | Don't ❌ |
|------|---------|
| Paste full problem context | Just ask "how to design" |
| Ask for implementation roadmap | Skip architectural planning |
| Request component breakdown | Try to code before planning |
| Iterate on the plan | Build from incorrect assumptions |

### Agent Mode (Exercise 5)
| Do ✅ | Don't ❌ |
|------|---------|
| Use @workspace context | Ask without project context |
| Reference files with #file | Repeat context manually |
| Let agent suggest structure | Dictate exact implementation |
| Validate agent suggestions | Accept everything blindly |

---

## 🔧 Testing Your Solutions

### Exercise 1 & 2 (Run locally)
```bash
cd exercises
python exercise_1.py
python exercise_2.py
```

### Exercise 3 (Chat-based)
- Copy suggested code into the file
- Test functions individually

### Exercise 4 & 5 (Design-focused)
- These are about understanding the architecture
- Document your design decisions
- Focus on the process, not just code

---

## ⚡ Troubleshooting

### "ModuleNotFoundError: No module named 'pandas'"
```bash
pip install pandas numpy
```

### "Copilot Inline not showing suggestions"
- Make sure GitHub Copilot extension is installed
- Press `Ctrl+I` after a comment or function definition
- Check that you have a Copilot subscription

### "Chat mode not working"
- Open Copilot Chat with `Ctrl+Shift+I`
- Make sure you're logged in to GitHub
- Check internet connection

### "Data file not found"
- Verify paths are relative (use `../data/filename.csv`)
- Run from the `exercises` directory
- Check file exists in `data/` folder

---

## 📊 Learning Outcomes Checklist

After completing all exercises, you should be able to:

- [ ] Use Copilot Inline for rapid code generation
- [ ] Accept and modify code suggestions effectively
- [ ] Use Chat mode for complex problem-solving
- [ ] Ask specific, effective questions to Copilot
- [ ] Use Planning mode for architectural decisions
- [ ] Break down complex problems with Agent mode
- [ ] Maintain code quality with Copilot
- [ ] Increase productivity 2-3x with Copilot
- [ ] Know when to use each Copilot mode
- [ ] Debug Copilot suggestions effectively

---

## 🎓 Next Steps After Exercises

1. **Apply to Real Work:** Use Copilot on your actual data engineering projects
2. **Experiment More:** Try different prompting techniques
3. **Share Knowledge:** Show teammates what you learned
4. **Advanced Copilot:** Explore custom instructions and workspace tuning
5. **Feedback Loop:** Report issues and suggestions to improve Copilot

---

## 📞 Need Help?

1. **Check Solutions:** Look in `solutions/` folder for reference implementations
2. **Re-read Hints:** Each exercise has specific tips
3. **Ask on Chat:** Use Copilot Chat to understand concepts better
4. **Search Docs:** Reference Pandas docs at https://pandas.pydata.org/docs/

---

**Happy coding! You're going to love using Copilot.** 🚀
