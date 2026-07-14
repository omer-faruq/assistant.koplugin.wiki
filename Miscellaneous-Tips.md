# Using book text as context for the prompt
This option enables sending the last read part of the book to AI to analyze. Using this option improves the quality of the AI's response. However, since this option sends a large amount of data to AI, it also increases the cost of the request. 

Currently on `configuration.lua`, there are two settings: 
  * `max_page_size_for_analysis`: for PDFs: max number of pages to get text from it to send to AI 
  * `max_text_length_for_analysis`: for all types: Max text size to send from book to AI 

## Usage areas:
 * X-ray, Recap: you should activate from the settings menu: "Use book text for x-ray and recap"
 * Ask a (general) question pop-up: Enable the related checkbox in the pop-up to activate this feature. 
 * Use on highlight popup: You should Enable the related checkbox in the popup to activate this feature.. For example, you can highlight a place, a person's name, enable this checkbox, and just ask, "What is this?" 
 * Some book-level built-in prompts use it by default: For example, "Summaries Using Highlight & Notes".
 * In your book-level custom prompts: see [this page](https://github.com/omer-faruq/assistant.koplugin/wiki/configuration#5-book-level-custom-prompts) for details.		