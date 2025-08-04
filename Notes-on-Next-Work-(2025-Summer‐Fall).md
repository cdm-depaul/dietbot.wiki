For the next stage, we will focus on improving the generation of empathetic responses.  In particular, we aim to generate conversation responses (from the bot) that, in addition to being empathetic, sound more natural and smooth like a real-world doctor-patient conversation.  

To that goal, we will fine-tune the backend LLM ('Jarvis', currently a Gemma3n model) with a doctor-patient conversation dataset -- in particular, the [**"MTS-Dialog dataset"**](https://github.com/abachaa/MTS-Dialog/tree/main) used in [ACL 2023 Workshop on 'ClinicalNLP 2023](https://clinical-nlp.github.io/2023/program.html)', shared task [MEDIQA-Chat Tasks](https://sites.google.com/view/mediqa2023/clinicalnlp-mediqa-chat-2023) (the conversation-generation track, "Note2Dialogue Generation").

Here is an example entry in the MTS-Dialogue dataset.
<pre>1,GENHX,
"The patient is a 25-year-old right-handed Caucasian female who presented to the emergency department with sudden onset of headache occurring at approximately 11 a.m. on the morning of the July 31, 2008.  She described the headache as worse in her life and it was also accompanied by blurry vision and scotoma.  The patient also perceived some swelling in her face.  Once in the Emergency Department, the patient underwent a very thorough evaluation and examination.  She was given the migraine cocktail.  Also was given morphine a total of 8 mg while in the Emergency Department.  For full details on the history of present illness, please see the previous history and physical.",
"Doctor: How're you feeling today?  
Patient: Terrible. I'm having the worst headache of my life. 
Doctor: I'm so sorry. Well you are only twenty five, so let's hope this is the last of the worst. Let's see how we can best help you. When did it start? 
Patient: Around eleven in the morning. 
Doctor: Today? 
Patient: Um no yesterday. July thirty first. 
Doctor: July thirty first O eight. Got it. Did it come on suddenly? 
Patient: Yeah. 
Doctor: Are you having any symptoms with it, such as blurry vision, light sensitivity, dizziness, lightheadedness, or nausea? 
Patient: I'm having blurry vision and lightheadedness.  I also can't seem to write well. It looks so messy. I am naturally right handed but my writing looks like I am trying with my left. 
Doctor: How would you describe the lightheadedness? 
Patient: Like there are blind spots. 
Doctor: Okay. How about any vomiting? 
Patient: Um no. I feel like my face is pretty swollen though. I don't know if it's related to the headache but it started around the same time. 
Doctor: Here in the E R, we'll do a thorough exam and eval to make sure nothing serious is going on. While we're waiting for your C T results, I'm going to order a migraine cocktail and some Morphine. 
Patient: Thank. Will the nurse be in soon? 
Doctor: Yes, she'll be right in as soon as the order is placed. It shouldn't be more than a few minutes. If it takes longer, then please ring the call bell."</pre>

It seems these kinds of doctor-patient dialogue datasets are used to <b>evaluate</b> LLMs, measuring the LLM responses primarily on 
1. Empathetic clinical responses/interactions
2. Summarization of clinical nodes
3. (Medical) Diagnostic accuracy 

using the human doctor's responses (or clinician's notes) as the gold standard, ground truth. Some previous works are listed in the "Bibliography" page.

The important point is that there has not been much work (at all) that tried to fine-tune LLMs to generate empathetic responses using a conversational dataset.  Note:
* Some previous work attempted to make LLMs generate empathetic responses <b>in general</b> (using available 'empathy' or 'emotion', not conversational, datasets).  Most of them applied supervised fine-tuning (SFT) on encoder-decoder models (so the model output is compared against the ground truth response in the data).
* Prior work that used conversational datasets did NO fine-tuning of LLMs. The 'utmost' efforts to learn from conversation datasets only attempted <b> few-shot learning</b> -- embedded in prompts.  That's a low-level solution.  It's also costly because it increases the number of tokens in the prompt.

We see an opportunity for <b>our novel contribution</b> in this line of research -- <b>proper fine-tuning of LLMs with conversation data to generate empathetic responses.</b>

However, there are several challenging issues.
1. Most importantly, conversation data consists of a series of <b>turn-taking</b>, paired dialogues (between the doctor and the patient).  This style of data fits well for learning encoder-decoder models (one patient utterance -> one doctor's response).  This scheme is similar to Machine Translation.
However, the backend LLM in our system is a decoder-only model (which only generates outputs, though based on prompts).  So <b>we must craft our own training dataset from the original dataset, carefully</b>, for our purpose.
2. Another big challenge is to incorporate conversation <b>history</b>.  The turn-taking dialogue scheme in above assumes that each dialogue is independent from other dialogues, i.e., NO HISTORY.  But we want to incorporate conversation history in the training (!) of the LLM model.
Facilitating memory in LLMs (how to) in general requires considerable planning (e.g., if it would be supported natively in the model, or in some other way outside the model).

The second issue of <b>fine-tuning with conversation history</b> may become the biggest contribution of our work.

To let you know, I have some ideas already ;) ;) ;)


 