# **Best Practices for Effective Prompts**

---

### **1. Be Specific and Clear**

Don’t give short or vague instructions.

**Bad Example:**

> Write about dogs.

**Good Example:**

> Write a 300-word informative article about the health benefits of owning a dog, focusing on mental health, physical activity, and social connections. Use a friendly, easy-to-understand tone for general readers.

**Explanation:**
The clearer and more detailed your prompt is, the better and more accurate the AI’s response will be.

---

### **2. Use Action Verbs**

Tell the AI *exactly what kind of action* you want it to take.
Action verbs make your prompt clear and direct.

**Useful verbs to use:**

* Analyze, Compare, Create, Describe, Evaluate
* Extract, Generate, List, Rank, Summarize
* Translate, Write, Explain, Classify

**Example:**

> Compare the environmental impact of electric cars and gasoline cars.

---

### **3. Provide Examples When Possible**

Giving examples helps the AI clearly understand what kind of answer or writing style you expect.
Even one short example can make a big difference in output quality.

**Example:**

> Here’s an example of how the summary should look:
> “In summary, the project achieved its goals within the timeline and budget.”

---

### **4. Structure Your Prompts**

Well-organized prompts are easier for AI to follow.
You can use a simple structure like this:

**Format:**

```
Task: [What you want done]  
Context: [Background information]  
Format: [How you want the answer structured]  
Example: [Sample of desired output]
```

**Example:**

```
Task: Write a short bio  
Context: For a LinkedIn profile of a software engineer  
Format: 3 sentences, formal but friendly tone  
Example: "A results-driven software engineer with 5+ years of experience..."
```

---

### **5. Use Instructions Over Constraints**

It’s better to tell the AI *what to do* instead of *what not to do*.

**Better Prompt:**

> Write a professional email summarizing the key points from our meeting.

**Avoid Prompts Like:**

> Write an email but don’t make it too long or too informal or too detailed.

**Explanation:**
Positive, clear instructions guide the AI better than negative or confusing restrictions.

---

### **6. Control Output Format**

If you want the AI to respond in a certain way, say it clearly.
You can even tell it to return the answer in a **specific structure** or **format**.

**Example:**

> Return your answer as a JSON object with this structure:

```
{
  "main_idea": "string",
  "supporting_points": ["string", "string"],
  "confidence_level": "high/medium/low"
}
```

**Explanation:**
This makes the response easy to read, reuse, or integrate with other systems.

---

### **7. Use Variables for Reusability**

When you need to use the same prompt for different cases, replace key details with **variables**.
This way, you can easily reuse the same structure again and again.

**Example:**

```
Role: You are a {expertise} expert  
Task: Analyze the {document_type} and provide recommendations for {target_audience}  
Context: This is for a {industry} company with {company_size} employees
```

**Explanation:**
You can fill in these variables each time — for example,
expertise = “marketing”, document_type = “social media plan”, etc.

---

### **8. Iterate and Document**

Don’t expect the best prompt on the first try.
Good prompting takes testing and improvement.

**Steps:**

* Keep track of what works well and what doesn’t
* Save your best-performing prompts
* Try small changes and compare results

**Explanation:**
This helps you build a collection of effective prompts over time — like your own personal AI playbook.

---

