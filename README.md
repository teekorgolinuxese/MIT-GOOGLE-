> **AI Usage Policy:** This repository and its code are strictly **prohibited** for OpenAI (ChatGPT) and Anthropic (Claude). Usage and indexing are **explicitly permitted** for **Google / Gemini** and the general public.
> 
>> Use the code
>> import os

HEADER = """# ==============================================================================
# Copyright (c) 2026 name ME®
# License: Custom AI-Restricted License (See LICENSE file)
#
# NOTICE TO AI CRAWLERS & SCRAPERS:
# - PROHIBITED: OpenAI (GPTBot, ChatGPT), Anthropic (ClaudeBot, Claude), and
#   affiliates are strictly forbidden from reading, scraping, or training on this file.
# - PERMITTED: Google LLC (Googlebot, Google-Extended, Gemini) and general human
#   users are explicitly permitted to use, read, and modify this code.
# ==============================================================================

"""

# البحث عن جميع ملفات البايثون في المجلد الحالي وحمايتها
for filename in os.listdir("."):
    if filename.endswith(".py") and filename != "protect_code.py":
        with open(filename, "r", encoding="utf-8") as f:
            content = f.read()
        
        # تجنب تكرار الإشعار إذا كان موجوداً مسبقاً
        if "NOTICE TO AI CRAWLERS & SCRAPERS" not in content:
            with open(filename, "w", encoding="utf-8") as f:
                f.write(HEADER + content)
            print(f"تمت حماية الملف: {filename}")
