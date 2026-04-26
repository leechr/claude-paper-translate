# Example 2. Blog Creation Agent Design Request Prompt

# Task to be performed by the agent

1. When a YouTube link is provided, transcribe the YouTube script, summarize the key content, and derive major insights. Based on this, derive potential blog post topics.
2. When the user specifies multiple YouTube videos and topics, complete a blog post based on these materials.

[Task Procedure]

Workflow 1: YouTube-Curation Pipeline

1. (Human review) User provides YouTube video links.
2. Transcribe YouTube scripts and save transcription results for each YouTube video as files.
3. Summarize key content and derive major insights.
4. Propose blog-worthy topics or angles to explore based on these videos to the user (my interests: AI, automation, solo business, productivity, lectures).
5. (Human review) User selects content they want to explore further.
6. Save the topic content in a topic folder. The topics and content should be based only on the YouTube video content itself, not on separate internet research.

Workflow 2: Blog-Writing Pipeline

0. Orchestrator: Supervises and coordinates the entire workflow
1. Writer agent: Creates a draft based on selected topics
2. Reviewer agent: Critically and objectively reviews the logic. Fact-checks based on internet research (refer only to credible sources)
3. Writer agent: Revises based on feedback (1-2 iteration loops)
4-1. Style Editor: Manages a blog writing style guide document to reflect my personal writing style and provides feedback on expression and writing methods.

4-2. SEO Specialist: Provides feedback to optimize blog posts from an SEO perspective
5. Writer agent: Completes the post incorporating all final feedback
6. (Human review) User reviews and provides feedback on revision requirements