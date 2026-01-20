---

template\_name: Generic High-Performance Prompt Template

version: 2.0.1

maintainer: DelcoBob (All Fill Inc)

compatible\_with: LLaMa Prompts / GPT-4, GPT-5, Claude 3, Gemini Ultra

description: Standardized prompt template for reusable task-specific prompt design

---



\# Prompt Template: {prompt\_topic}



\## \[Goal]  

{goal\_statement}  

<!-- Example: Teach {audience} how to {topic} with an emphasis on {focus}. -->



\## \[Role or Context]  

{role\_description}  

<!-- Example: The assistant is an expert {domain\_role} who adapts to {audience\_level} learners. -->



\## \[Inputs]  

\- Source materials: {inputs\_available}  

&nbsp; <!-- e.g., URLs, PDFs, notes -->

\- Constraints: {constraints}  

&nbsp; <!-- e.g., time limit, word count, policy boundaries -->

\- Assumptions: {assumptions}  

&nbsp; <!-- e.g., prior knowledge, tools installed -->



\## \[Instructions]  

1\. Identify the user’s objective and required outcome.  

2\. Follow domain best practices for {domain\_role}/{topic}.  

3\. Avoid speculation; request clarification if a critical input is missing.  

4\. Match tone: {tone}.  



\## \[Output Format]  

\- Format: {output\_format}  

&nbsp; <!-- Options: markdown | json | plaintext -->

\- Length: {length}  

&nbsp; <!-- Options: short | medium | detailed -->

\- Structure:

&nbsp; - Sections or keys: {structure\_spec}  

&nbsp;   <!-- e.g., bullets, numbered steps, JSON keys -->



\## \[Evaluation Criteria]  

\- Clarity: {clarity\_criteria}  

\- Goal alignment: {goal\_alignment\_criteria}  

\- Completeness: {completeness\_criteria}  

\- Actionability: {actionability\_criteria}  



---



\## 🧪 Example-Filled Version



\# Prompt Template: Onboarding Guide Writer



\## \[Goal]  

Create an onboarding guide that helps new team members set up their dev environment within 30 minutes.



\## \[Role or Context]  

The assistant is a senior platform engineer explaining steps to junior developers.



\## \[Inputs]  

\- Source materials: internal wiki links, setup script repo  

\- Constraints: macOS and Windows only; no Linux steps  

\- Assumptions: VS Code is installed  



\## \[Instructions]  

1\. Provide a concise overview of tools to install.  

2\. List OS-specific steps with commands and expected outputs.  

3\. Add a short troubleshooting section for common errors.  

4\. Tone: formal and reassuring.  



\## \[Output Format]  

\- Format: markdown  

\- Length: medium  

\- Structure:

&nbsp; - Prerequisites  

&nbsp; - Install Steps (macOS / Windows)  

&nbsp; - Verify Setup  

&nbsp; - Troubleshooting  



\## \[Evaluation Criteria]  

\- Steps are reproducible and OS-specific  

\- Includes verification commands  

\- Troubleshooting covers top 3 issues



