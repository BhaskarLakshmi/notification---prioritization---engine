
## 📊 Features Implemented

✔ Notification classification (Now / Later / Never)  
✔ Exact duplicate prevention  
✔ Alert fatigue rate limiting  
✔ Expiry handling  
✔ Decision explainability  
✔ In-memory user history tracking  

---

## 🛠️ Technology Used

- Python  
- Google Colab  
- Basic rule-based decision engine  

---

## 🧪 Sample Output Cases

### 🟢 Now
Urgent system alert → Sent immediately

### 🟡 Later
6th notification within 1 hour → Deferred

### 🔴 Never
Expired or duplicate notification → Suppressed

---

## 🔄 How to Run

1. Open the `.ipynb` file in Google Colab
2. Run all cells
3. Use provided test cases to simulate:
   - Now
   - Later
   - Never
4. Reset system state before new tests if required

---

## 📈 Scalability Improvements (Future Scope)

- Replace rule engine with ML scoring model
- Add semantic duplicate detection
- Integrate persistent database
- Add async scheduling queue
- Add monitoring & analytics dashboard

---

## 👤 Author

**Bhaskar Lakshmi**  
AI/ML Enthusiast  
Round 1 Submission – Cyepro Solutions
