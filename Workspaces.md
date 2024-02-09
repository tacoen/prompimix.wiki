# Streamlining Prompt Construction

![10 122 2 10_prompimix_web_](https://github.com/tacoen/prompimix/assets/118434/3e3e7e9c-d5bf-43e6-8d94-13d79ef470fa)

The Prompimix "Workspaces" interface is a powerful tool designed to enhance your prompt construction experience. With its intuitive layout and user-friendly features, it empowers you to effortlessly generate compelling descriptions, narratives, and more. Let's take a closer look at its key components:
1. Constructive Text Area: Located at the top of the interface, the constructive text area provides a blank canvas where you can unleash your creativity. Whether you're starting from scratch or refining an existing prompt, this versatile space allows you to effortlessly craft engaging content.
2. Thoughtful Table of Contents (TOC): Situated on the left side, the TOC acts as your prompt subject guide. It presents a comprehensive list of topics, ensuring you never run out of inspiration. Simply browse through the TOC to discover an array of captivating themes that will breathe life into your prompts.
3. Dynamic Word List: On the right side of the interface, you'll find a dynamic list of words. Unlike traditional static word banks, this interactive feature enables you to click on individual words, instantly incorporating them into your prompt. This way, you can effortlessly diversify your vocabulary and tailor your prompts to evoke the desired emotions and responses.

# Toolbar

![10 122 2 10_prompimix_web_ (8)](https://github.com/tacoen/prompimix/assets/118434/57ffd53b-3afe-4986-9081-8645cf147339)

| Button | Description |
| --- | --- |
| ![10 122 2 10_prompimix_web_ (15)](https://github.com/tacoen/prompimix/assets/118434/b0e61023-408a-4a18-ac78-86e74948cd93)| Clear your prompt |
| ![10 122 2 10_prompimix_web_ (16)](https://github.com/tacoen/prompimix/assets/118434/fc4cc26f-adb7-4b5e-80d1-382fba7954ba)| Trim your prompt |
| ![10 122 2 10_prompimix_web_ (17)](https://github.com/tacoen/prompimix/assets/118434/7facf809-a0f1-487b-94d9-37a26e50eed2)| Mixer character input, you can mix several word and blend it with prompt mixer. Please note, that some engine/model doesn't use this technic, and only use `(spaces)` and `(coma)` |
| ![10 122 2 10_prompimix_web_ (13)](https://github.com/tacoen/prompimix/assets/118434/ef1b3e86-296b-4cb4-8ba4-b39a373e2f95)| **Randomize** Generate the random prompt base on your selected template, You can select and create/edit your prompt template in [Template Maker](Template). Yeah! Surprise! |
| ![10 122 2 10_prompimix_web_ (12)](https://github.com/tacoen/prompimix/assets/118434/aee93b53-a3ea-40df-b03c-5a9b3c4f55cd)| It does what it say, copy your generated text to image prompt | 
| ![10 122 2 10_prompimix_web_ (14)](https://github.com/tacoen/prompimix/assets/118434/b163e3d0-a723-4cb7-b3b1-d55292f0bae2)| Save your prompt to [Prompt Archives](Crafted). |

# Textarea

![10 122 2 10_prompimix_web_ (9)](https://github.com/tacoen/prompimix/assets/118434/0f5ed4fc-a5a8-47e1-bfb0-af7c22d42086)


# Search

![10 122 2 10_prompimix_web_ (11)](https://github.com/tacoen/prompimix/assets/118434/01f89595-1bbd-4e13-900d-979e1cb600b7)

Use this filter to search/sort and find any related prompts. (e.g. "photo" will highlighted "**photo**realistic", "editorial **photo**graphy", and anything that has the word photo on it) 

![10 122 2 10_prompimix_web_ (21)](https://github.com/tacoen/prompimix/assets/118434/3b42d4be-9c92-452c-bc2b-80fb5253835d)


# New Prompts


![10 122 2 10_prompimix_web_ (10)](https://github.com/tacoen/prompimix/assets/118434/bb9b3dfe-c736-4548-b49e-d471ef7d0863)

Hit the 'New selection' on TOC, to create a new item list, or the edit button to edit the existed one.

![10 122 2 10_prompimix_web_ (18)](https://github.com/tacoen/prompimix/assets/118434/4a268e34-68d2-4ff6-8459-ec6f34f4e327)
All Prompt items collections in csv format, without quotes.

Entry like:
```
Stunning
Hot
Sultry
Hot
fine ,cool, noted
```

* Entries Will become trimmed, ASC sorted and unique: `cool,fine,hot,noted,sultry,stunning`
* newlines(`\n`) will treated as coma




# Prefix, suffix

![10 122 2 10_prompimix_web_ (19)](https://github.com/tacoen/prompimix/assets/118434/6eff5f5f-fc2c-40b4-8ecd-9a3dc9a25f7c)

* Prefix (before your words) and Suffix(after your words) will be added everything you use the prompt.
* Yes, you can even put a static prompt on it like 'anime art by' (prefix) then ` in dynamic angle' (suffix)

# Edit

You can edit is as textfile, convert "," to newlines(`\n`)  will be so helpful (planned)

See: [Tips to create promp item list](prompt)
