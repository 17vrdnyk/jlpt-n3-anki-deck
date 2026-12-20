![JLPT N3](./assets/repo-cover.svg)

# 🇯🇵 JLPT N3 Anki Deck + Gemini AI Integration

Welcome! 👋  
This repository contains my **JLPT N3 Anki deck** and **instructions to import, customize, and use it**.

---

## 📚 What’s Inside

You’ll find:

- 🧩 What an **Anki deck** is  
- 📘 What this deck includes and why it’s useful  
- ⚡ Quick import steps (copy-paste friendly)  
- 🔑 How to add your **Google Gemini API key** to the card template  
- 🧠 Tips, warnings, and troubleshooting  

---

## 💡 What Is an Anki Deck?

**Anki** is a spaced-repetition flashcard program designed to help you memorize **vocabulary, kanji, grammar, and example sentences** efficiently.  

An **Anki deck** (`.apkg` file) contains:
- Cards  
- Note types  
- Templates  
- Media (audio/images)  
- Tags  

You can either:
- 📥 Import an existing deck (like this one), or  
- ✏️ Create your own from scratch.

---

## 🀄 About This Deck

This repository provides **`N3 2000.apkg`** — a ready-to-import **JLPT N3-level deck**.

### ✨ Key Features
- **2000+ N3-level vocabulary cards**
- **Kanji breakdowns** 
- **Example sentences** and usage notes
- **Placeholders** for:
  - 🤖 Gemini AI outputs (synonyms, slang, extra example sentences)

### 💬 Why Use This Deck?

With built-in **Gemini AI integration** (requires your Google API key),  
you can automatically generate:
- Synonyms  
- Extra example sentences  
- Extended kanji breakdowns
- slangs

All directly inside your Anki cards!

---

## ⚙️ Quick Import (Step-by-Step)

1. **Download**  
   Get `N3 2000.apkg`,`Japanese slangs` from the **[Releases](../../releases)** page or the **`assets/`** folder.

2. **Open Anki**
    ![Anki screen · homepage](./images/homepage.jpg)
    
3. **Import the Deck**
   - Click the **three dots (⋮)** in the top-right corner → **Import**
   ![Anki screen · 3dots](./images/3dots.jpg)
   - Choose **Deck Package (.apkg)** 
   ![Anki screen · import1](./images/import1.jpg)
   - Select `N3 2000.apkg` from your Downloads folder → click **Import**
    ![Anki screen · import2](./images/import2.jpg)
4. **Done! 🎉**
   - You’ll now see **N3 2000** listed on your Anki home screen.

---

## 📦 Next Steps

👉 [How to Enable the Gemini AI Integration](#-how-to-enable-the-gemini-ai-integration-insert-your-api-key)
## 🚀 How to Get a Free Google Gemini API Key

Here is a step-by-step guide to get your free API key from Google AI Studio.

1.  **Go to Google AI Studio**
    * Navigate to the official website:
        ```
        [https://aistudio.google.com](https://aistudio.google.com)
        ```
    * You will be prompted to sign in with your **personal Google account** (e.g., your @gmail.com account).

2.  **Agree to the Terms**
    * If it's your first time, read and agree to the Terms of Service to continue.

3.  **Find the API Key Page**
    * Once on the main dashboard, look for the **"Get API key"** option in the left-hand navigation menu and click it.

4.  **Generate Your Key**
    * On the API key page, click the button that says **"+ Create API key in new project"**.

5.  **Copy Your Key**
    * A new API key will be generated and will appear in a pop-up or in the list.
    * Copy this long string of letters and numbers.

> ### ⚠️ **IMPORTANT: Keep Your Key Secret!**
>
> * Treat your API key like a password.
> * **DO NOT** paste the key directly into your code .
---

# How to Enable the Gemini AI Integration (Insert Your API Key)

### 🧠 Note
This deck uses a custom note type called **`2000N3単語textbook`**.  
You’ll need to edit its **card template** to insert your **Google Gemini API key**.

---

## 🔧 Steps to Enable Gemini AI Integration

1. **Open Note Type Settings**
   - From the Anki home screen, click the **three dots (⋮)** in the upper right corner.
     ![Anki screen · homepage](./images/homepage.jpg)
     ![Anki screen · 3dots](./images/3dots.jpg)
   - Select **Manage Note Types**.
     ![Anki screen · managenotetype](./images/managenotetype.jpg)

2. **Edit the Custom Note Type**
   - Choose **`2000N3単語textbook`** → click **Edit Cards**.
     ![Anki screen · edit](./images/edit.jpg)
   - The card editor will open.

3. **Locate the Card Template**
   - In the editor, you’ll see **Card 1** and **Card 2**.
     ![Anki screen · editback](./images/editback.jpg)
   - Select **Card 1**, then choose the **Back Template** tab (middle tab, next to “Styling / CSS”).

4. **Insert Your API Key**
   - Find the following line in the template code (<!-- Gemini API Generation Section -->):
     ```js
     const apiKey = " PUT YOUR API KEY HERE ";
     ```
   - Replace it with your actual Google API key (from Google Cloud or Google Studio), for example:
     ```js
     const apiKey = "AIza...YOUR_KEY_HERE...xyz";
     ```
   - 
``` 
<!-- Gemini API Generation Section -->
<hr>
<div id="gemini-container" style="font-family: sans-serif; margin-top: 20px; text-align: left;">
    <h3 style="font-size: 18px; color: #333; border-bottom: 1px solid #ccc; padding-bottom: 5px;">AI-Generated Context</h3>
    
    <button id="generate-btn" onclick="generateGeminiContent('{{Japanese}}')" style="font-size: 14px; padding: 8px 12px; border-radius: 5px; border: 1px solid #007bff; background-color: #007bff; color: white; cursor: pointer;">
        Generate Example
    </button>
    
    <div id="gemini-loader" style="display: none; margin-top: 10px;">Loading...</div>
    <div id="gemini-error" style="display: none; margin-top: 10px; color: red; border: 1px solid red; padding: 8px; border-radius: 4px;"></div>
    
    <div id="gemini-output" style="display: none; margin-top: 15px;">
        <div style="margin-bottom: 15px;">
            <b style="font-size: 16px;">Practical Sentence:</b>
            <p id="gemini-furigana" style="font-size: 20px; margin: 5px 0;"></p>
            <p id="gemini-translation" style="font-size: 14px; color: #555; font-style: italic; margin: 0;"></p>
        </div>

        <div style="margin-bottom: 15px;">
            <b style="font-size: 16px;">Kanji Breakdown:</b>
            <div id="gemini-kanji-breakdown" style="font-size: 14px; margin-top: 5px;"></div>
        </div>
        <div>
            <b style="font-size: 16px;">Related Vocabulary:</b>
            <div id="gemini-alternatives" style="font-size: 14px; margin-top: 5px;"></div>
        </div>
    </div>
</div>
<style>
    /* Basic styling for ruby characters */
    ruby { ruby-position: over; }
    rt { font-size: 0.7em; color: #444; }
</style>

<script>
  /**
    * Parses a string with furigana and converts it to HTML <ruby> tags.
    * Example: "日本語(にほんご)" becomes "<ruby>日本語<rt>にほんご</rt></ruby>"
    */
  function parseFurigana(text) {
    if (!text) return '';
    const furiganaRegex = /([\u4e00-\u9faf\u3400-\u4dbf]+)\(([\u3040-\u309f]+)\)/g;
    return text.replace(furiganaRegex, '<ruby>$1<rt>$2</rt></ruby>');
  }

  /**
    * Main function to call the Gemini API and update the card.
    */
  async function generateGeminiContent(vocab) {
    // UI elements
    // const apiKeyInput = document.getElementById('gemini-api-key'); // *** REMOVED ***
    const generateBtn = document.getElementById('generate-btn');
    const loader = document.getElementById('gemini-loader');
    const errorDiv = document.getElementById('gemini-error');
    const outputDiv = document.getElementById('gemini-output');
    
    // Set UI to loading state
    generateBtn.disabled = true;
    generateBtn.style.backgroundColor = '#aaa';
    loader.style.display = 'block';
    errorDiv.style.display = 'none';
    outputDiv.style.display = 'none';

    // *** MODIFICATION START ***
    // Removed the logic that reads from the input field
    // *** MODIFICATION END ***


    // API configuration
    // *** MODIFICATION START ***
    // Paste your API key here between the quotes
    const apiKey = " PUT YOUR API KEY HERE "; 
    // *** MODIFICATION END ***

    const model = "gemini-2.5-flash-preview-09-2025";
    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`; // This now uses the hardcoded key

    // Check if the key is still the placeholder
    if (apiKey === "YOUR_API_KEY_HERE" || !apiKey) {
        errorDiv.textContent = "Please edit the card template and paste your API key into the 'YOUR_API_KEY_HERE' placeholder.";
        errorDiv.style.display = 'block';
        generateBtn.disabled = false;
        generateBtn.style.backgroundColor = '#007bff';
        loader.style.display = 'none';
        return; // Stop if no key
    }

    // *** ADDITION START ***
    // The prompt asking for a specific JSON structure, now including kanji breakdown
    const prompt = `For the Japanese vocabulary word "${vocab}", provide a practical, real-world example sentence, a kanji breakdown, and related words. Respond ONLY with a JSON object matching the specified schema.

- The sentence should be common and natural, not a textbook example.
- Provide furigana for all kanji in the format: 漢字(かんじ).
- Provide a natural English translation.
- For the kanji breakdown, provide an array where each object contains the 'kanji' character and its 'meaning' in the context of the word. If the word is kana-only, provide an empty array.
- Find synonyms, common slang, and related onomatopoeia. If a category is not applicable, provide an empty array.`;
    // *** ADDITION END ***

    const payload = {
      contents: [{ parts: [{ text: prompt }] }],
      generationConfig: {
        responseMimeType: "application/json",
        responseSchema: {
          type: "OBJECT",
          properties: {
            furigana: { type: "STRING", description: "The sentence with furigana in the format: 漢字(かんじ)." },
            translation: { type: "STRING", description: "The natural English translation." },
            
            // *** ADDITION START ***
            // New schema property for the kanji breakdown
            kanjiBreakdown: {
              type: "ARRAY",
              description: "A breakdown of each kanji in the word.",
              items: {
                type: "OBJECT",
                properties: {
                  kanji: { type: "STRING", description: "The kanji character." },
                  meaning: { type: "STRING", description: "The contextual meaning of the kanji." }
                },
                required: ["kanji", "meaning"]
              }
            },
            // *** ADDITION END ***

            alternatives: {
              type: "OBJECT",
              description: "Related vocabulary.",
              properties: {
                synonyms: { type: "ARRAY", items: { type: "STRING" } },
                slang: { type: "ARRAY", items: { type: "STRING" } },
                onomatopoeia: { type: "ARRAY", items: { type: "STRING" } }
              }
            }
          },
          // *** ADDITION START ***
          // Added 'kanjiBreakdown' to the required list
          required: ["furigana", "translation", "kanjiBreakdown", "alternatives"]
          // *** ADDITION END ***
        }
      }
    };
    
    // API Request Logic
    try {
      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      if (!response.ok) {
        throw new Error(`API error! Status: ${response.status}`);
      }

      const result = await response.json();
      const textContent = result.candidates?.[0]?.content?.parts?.[0]?.text;

      if (!textContent) {
        throw new Error("Received an empty response from the API.");
      }
      
      const data = JSON.parse(textContent);
      
      // Update UI with the generated data
      document.getElementById('gemini-furigana').innerHTML = parseFurigana(data.furigana);
      document.getElementById('gemini-translation').textContent = data.translation;
      
      // *** ADDITION START ***
      // Populate the new Kanji Breakdown section
      const kanjiContainer = document.getElementById('gemini-kanji-breakdown');
      kanjiContainer.innerHTML = ''; // Clear previous results
      
      if (data.kanjiBreakdown && data.kanjiBreakdown.length > 0) {
        let kanjiHtml = '<ul style="margin: 0; padding-left: 20px;">';
        data.kanjiBreakdown.forEach(item => {
          kanjiHtml += `<li style="margin-bottom: 5px;"><b style="font-size: 1.1em;">${item.kanji}</b>: ${item.meaning}</li>`;
        });
        kanjiHtml += '</ul>';
        kanjiContainer.innerHTML = kanjiHtml;
      } else {
        kanjiContainer.innerHTML = '<i style="color: #555;">(No kanji in this word)</i>';
      }
      // *** ADDITION END ***

      const altContainer = document.getElementById('gemini-alternatives');
      altContainer.innerHTML = ''; // Clear previous results

      const createList = (title, items) => {
        if (!items || items.length === 0) return '';
        return `<div style="margin-bottom: 8px;"><b>${title}:</b> ${items.join(', ')}</div>`;
      };
      
      altContainer.innerHTML += createList('Synonyms', data.alternatives.synonyms);
      altContainer.innerHTML += createList('Slang/Casual', data.alternatives.slang);
      altContainer.innerHTML += createList('Onomatopoeia', data.alternatives.onomatopoeia);
      
      outputDiv.style.display = 'block';
      generateBtn.style.display = 'none'; // Hide button after success

    } catch (error) {
      console.error("Gemini API call failed:", error);
      errorDiv.textContent = `Failed to generate content. Please try again. (${error.message})`;
      errorDiv.style.display = 'block';
      generateBtn.disabled = false; // Re-enable button on failure
      generateBtn.style.backgroundColor = '#007bff';
    } finally {
      loader.style.display = 'none';
    }
  }

  // *** MODIFICATION START ***
  // Removed the function that read from session storage
  // *** MODIFICATION END ***
</script>
```
  
5. **Save & Close**
   - Save the template and close the editor.  
   - The deck will now be able to use the Gemini AI API calls (if enabled by the template logic).

---

## 🔑 Where to Get Your Google API Key

A detailed guide will be provided in this repo under `API_SETUP.md`, explaining how to generate a **free/limited Google Gemini API key** using **Google Cloud / Google AI Studio**.

---

## 🧩 Recommended Anki Settings

| Setting | Suggested Value | Notes |
|----------|------------------|-------|
| **New cards/day** | 20–50 | Adjust to your study schedule |
| **Max reviews/day** | 200–500 | Prevent hitting limits while catching up |

---

## 🛠️ Troubleshooting

- **Nothing appears after importing:**  
  Ensure you imported `N3 2000.apkg`. Check under **Browse → Decks**.

- **API calls fail:**  
  Verify your API key and internet connection.  
  Check the browser console or Anki addon logs for errors.

- **Missing media (audio/images):**  
  Confirm the `audio/` folder exists in Anki’s media collection or re-import the media zip.

---

## 📜 License & Usage

This deck is intended for **personal study use only**.  
If you want to **sell or redistribute** the full `.apkg`, please contact me first.

For non-commercial sharing, consider using a **Creative Commons license** such as:  
**CC BY-NC-SA** (Attribution-NonCommercial-ShareAlike)

---

## 📘 Coming Soon

- `API_SETUP.md`: Step-by-step guide with screenshots for getting a Gemini API key  
- `CONTRIBUTING.md`: Guidelines for contributing new examples, audio updates, or tag cleanups

---

## 🤝 Contributing

Pull requests are welcome!  
You can help by:
- Improving example sentences  
- Adding missing audio  
- Cleaning up tags or formatting  

Please follow the contribution guidelines (once `CONTRIBUTING.md` is added).

---

## 📩 Contact

If you have questions or need an editable **CSV version** of the deck:
- Open an **Issue** on this repository, or  
- Email me at: **your@email**

---

✨ *If you’d like, I can also generate the following for you:*
- **`API_SETUP.md`** → A step-by-step guide (with screenshots) for generating a Gemini API key  
- **`README_install.md`** → A beginner-friendly install guide for Anki users

---

[← Varad Naik · Project index](https://github.com/17vrdnyk)
