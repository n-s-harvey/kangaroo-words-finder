# kangaroo-words-finder
A tool to find "Kangaroo Words" as coined by Vsauce's Michael Stevens. 

## What is a "Kangaroo Word"?
All of these ideas are from Michael Stevens' [original video](https://youtu.be/Qpv89g-861M?si=jV5YChgQYeaceo7U) 
- A **kangaroo word** is a "word that contains synonyms - little baby versions of themselves - within their 'pouches' (their spellings)"
- **Twin kangaroo words** contain *two* synonyms of themselves 
- **Grand kangaroo words** contain a synonym that *also* contains a synonym
- **Anti-kangaroo words** contain an antonym of themselves 

## How do I use this tool?

You can use the included thesaurus (which uses the open-source [Moby Thesaurus II](https://github.com/words/moby) ), or you can provide your own thesaurus in this format:

<details>

<summary>User-provided thesaurus format</summary>

- You can provide your own thesaurus in a `.txt` file. 
- It must be formatted with this structure, where the root word is at the beginning of the line, and the related words are comma-separated:
```text
root word,first related word,second related word...
another root word,its first related word,second related word...
```

Example from the included thesaurus:
```text
amazing,astonishing,astounding,awesome,breathtaking,confounding,dazzling,extraordinary,eye-opening,fabulous,mind-boggling,miraculous,overwhelming,prodigious,remarkable,spectacular,staggering,startling,strange,stunning,stupendous,surprising,wonderful,wondrous
amethystine,lavender,lilac,livid,magenta,mauve,mulberry,orchid,pansy-purple,plum-colored,plum-purple,purple,purplescent,purplish,purply,purpurate,purpure,purpureal,purpurean,purpureous,raisin-colored,violaceous,violet
```

</details>

----------

<details>

<summary><h2>Development Roadmap</h2></summary>

## User Stories for Development

- [ ] As a user, when I launch the program from the command line, I am prompted to choose between a default thesaurus or my own. 
- [ ] As a user, when I launch the program from the command line and choose to use my own thesaurus, I can specify the filepath. 
- [ ] As a user, when I launch the program from the command line with an invalid path to my own thesaurus, I will receive an error message.

</details>

