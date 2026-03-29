# Gemini
from openai import OpenAI

client = OpenAI(
    api_key="你的實際 API Key",
    base_url="https://g4f.space/api/gemini",
)

response = client.chat.completions.create(
    model="models/gemini-2.5-flash",
    messages=[
        {"role": "user", "content": "請用繁體中文簡短介紹你自己。"}
    ],
    temperature=0.7,
)

result = response.choices[0].message.content

# pollinations
from openai import OpenAI

client = OpenAI(
    api_key="你的實際 API Key",
    base_url="https://g4f.space/api/pollinations",
)

response = client.chat.completions.create(
    model="openai",
    messages=[
        {"role": "user", "content": "請用繁體中文簡短介紹你自己。"}
    ],
    temperature=0.7,
)

result = response.choices[0].message.content

# perplexity
from openai import OpenAI

client = OpenAI(
    api_key="你的實際 API Key",
    base_url="https://g4f.space/api/perplexity",
)

response = client.chat.completions.create(
    model="auto",
    messages=[
        {"role": "user", "content": "請用繁體中文簡短介紹你自己。"}
    ],
    temperature=0.7,
)

result = response.choices[0].message.content