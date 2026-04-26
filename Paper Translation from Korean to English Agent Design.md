# Task to be performed by the agent

Translating an Korean paper PDF to create a English paper PDF. The purpose is to save the English paper PDF as a neatly formatted PDF file for archiving.

[Task Procedure]
1. The paper PDF is located in a folder. Specify the PDF.
2. Extract elements such as tables, diagrams, and figures from the original paper by cropping and save them.
3. (Human review) Have a person review whether the extracted images were captured properly without omissions.
4. Translate Korean -> English while maintaining the original layout (the agent directly performs the translation, and if there's a lot, run multiple agents in parallel to divide the translation work).
5. Reassemble and complete the translated PDF to fit the original layout.
6. (Human review) A person reviews the final translation results and points out parts that need modification, then only those parts are quickly revised.