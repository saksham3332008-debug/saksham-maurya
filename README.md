# saksham-maurya 
this is a Ai email assistant project

# ==========================================
# STEP 1: AI EMAIL ASSISTANT
# ==========================================

from openai import OpenAI
import os
import json

# ------------------------------------------
# API KEY
# ------------------------------------------

client = OpenAI(
    api_key=os.getenv("OPENAI_API_KEY")
)

# ------------------------------------------
# EMAIL INPUT
# ------------------------------------------

sender = input("Enter sender email: ")

subject = input("Enter email subject: ")

print("\nPaste your email body below.")
print("Type END on a new line when finished.\n")

body_lines = []

while True:
    line = input()

    if line.strip() == "END":
        break

    body_lines.append(line)

body = "\n".join(body_lines)


# ------------------------------------------
# AI PROMPT
# ------------------------------------------

prompt = f"""
You are an advanced AI Email Assistant.

Analyze the following email.

SENDER:
{sender}

SUBJECT:
{subject}

EMAIL:
{body}

Perform these tasks:

1. Summarize the email.
2. Detect priority:
   LOW, MEDIUM, or HIGH.
3. Categorize the email.
4. Extract tasks.
5. Extract deadlines.
6. Detect spam/phishing risk.
7. Detect sentiment.
8. Detect meetings/events.
9. Suggest the next action.
10. Generate a professional reply.

Return ONLY valid JSON.

Use this structure:

{{
    "summary": "",
    "priority": "",
    "category": "",
    "tasks": [],
    "deadlines": [],
    "security": {{
        "risk": "",
        "reason": ""
    }},
    "sentiment": "",
    "meetings": [],
    "recommended_action": "",
    "reply": ""
}}
"""


# ------------------------------------------
# SEND EMAIL TO AI
# ------------------------------------------

response = client.chat.completions.create(
    model="gpt-4.1-mini",
    temperature=0.2,
    response_format={
        "type": "json_object"
    },
    messages=[
        {
            "role": "system",
            "content": "You are a professional email intelligence AI."
        },
        {
            "role": "user",
            "content": prompt
        }
    ]
)


# ------------------------------------------
# GET AI RESULT
# ------------------------------------------

result = json.loads(
    response.choices[0].message.content
)


# ------------------------------------------
# DISPLAY RESULT
# ------------------------------------------

print("\n")
print("=" * 60)
print("        AI EMAIL ASSISTANT RESULT")
print("=" * 60)

print("\nSUMMARY:")
print(result["summary"])

print("\nPRIORITY:")
print(result["priority"])

print("\nCATEGORY:")
print(result["category"])

print("\nTASKS:")

for task in result["tasks"]:
    print("•", task)

print("\nDEADLINES:")

for deadline in result["deadlines"]:
    print("•", deadline)

print("\nSECURITY:")
print("Risk:", result["security"]["risk"])
print("Reason:", result["security"]["reason"])

print("\nSENTIMENT:")
print(result["sentiment"])

print("\nMEETINGS:")

for meeting in result["meetings"]:
    print("•", meeting)

print("\nRECOMMENDED ACTION:")
print(result["recommended_action"])

print("\nAI SUGGESTED REPLY:")
print(result["reply"])

print("\n" + "=" * 60)
