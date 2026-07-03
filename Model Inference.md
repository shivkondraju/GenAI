 Many a times, we or our friends and colleagues might have received response from an LLM which turned out to be factually incorrect.  This creates problems in critical tasks and raises questions about dependability of the model. Stakes are even higher when developing/configuring an LLM or SLM for an organization.

I have been learning Architecture and Implementation of GenAI in organizations and this is a series of my learning which I would like to share with my brethren of LinkedIn.

 Today, I want to discuss about few inference Settings which can affect the LLM response. Understanding and implementing these can transform one who hopes for a good response to someone who engineers a reliable result.

    Note: These are not just mere knobs to twist randomly but precise controls that determine how a language model makes decisions 

Temperature: Defines how ‘creative’ or ‘conservative’ a model’s choices for the next token are.

Values vary from 0 to >1

Low temperature – response more focused

High temperature – Response more creative or random

Temperature 0: Is used for classification also called greedy decoding

Temperature 0.1 -0.7: Conservative

Low temperature keeps model focused on high- probability token. Response is consistent, predictable with minor variations

Used for :

·         Customer service chatbots (for consistent brand voice)

·         Data Extraction (reliable, structured outputs)

·         Summarization (factual, concise summaries)

·         To follow specific instructions precisely

 To Temperature 0.7 – 1.0: Balanced

This range balances creativity and coherence. Model has freedom to explore more options while still favoring probable ones

Used for:

·         Creative writing

·         Brainstorming

·         Conversational chat

·         General purpose assistant

Temperature >1.0: Highly Random

High temperature makes even low probability token likely to be selected. Outputs are more creative, strange and incoherent. Most applications don’t need this.

Used for:

·         Experimental creative writing

·         Generating diverse options for later filtering

·         Exploring unusual model behaviors

    Note: I noticed Temperature is not available to adjust on Claude Opus 4.7 and later models. 

Max Tokens / Max Length : To Control Output Length

To set a hard limit on number of tokens a model can generate. When the limit is reached, model stops generating token even mid-sentence.

Higher Max length / max token : Longer and creative response

Lower Max length / max token: Precise Response

 
Stop Sequences: When token generation Ends

Model stops generating tokens when a specific word or character is encountered


Top P / Nucleus Sampling: Alternative to Temperature

Model selects smaller set of words to predict which have cumulative probability greater than the threshold (P). This concentrates model response on high probability outcomes. Instead of flattening the distribution (more creative response) , it truncates it.

Top is used to avoid nonsensical low probability tokens.

    Note: For most applications, use Temperature. Top P is to be used when you specifically want to exclude unlikely tokens regardless of distribution shape. 


No GenAI was used to write this article. Expect grammatical inconsistencies 
