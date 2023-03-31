***
***

# Contents

[Abstract](#abstract)

[1. Introduction](#1-introduction)

[2. Natural Language Processing (NLP)](#2-natural-language-processing-nlp)

  * [2.1 What is NLP?](#21-what-is-nlp)

    > [2.1.1 Natural-Language Understanding (NLU)](#211-natural-language-understanding-nlu)

    > [2.1.2 Natural Language Generation (NLG)](#212-natural-language-generation-nlg)

  * [2.2 NLP Techniques](#22-nlp-techniques)

    > [2.2.1 Sentiment Analysis](#221-sentiment-analysis)

    > [2.2.2 Tokenization](#222-tokenization)

    > [2.2.3 Stop Word Removal](#223-stop-word-removal)

    > [2.2.4 Keyword Extraction](#224-keyword-extraction)

    > [2.2.5 Stemming](#225-stemming)

    > [2.2.6 Lemmatization](#226-lemmatization)

    > [2.2.7 POS Tagging](#227-pos-tagging)

    > [2.2.8 Named Entity Recognition](#228-named-entity-recognition)

[3. Chatbots](#3-chatbots)

  * [3.1 What is Chatbot?](#31-what-is-chatbot)

  * [3.2 History of Chatbot](#32-history-of-chatbot)

  * [3.3 Chatbot Methods](#33-chatbot-methods)

    > [3.3.1 Menu/Button Based Chatbots](#331-menubutton-based-chatbots)

    > [3.3.2 Rule-Based Chatbots (Linguistic Based)](#332-rule-based-chatbots-linguistic-based)

    > [3.3.3 Keyword Recognition-Based Chatbots](#333-keyword-recognition-based-chatbots)

    > [3.3.4 Machine Learning Chatbots](#334-machine-learning-chatbots)

    > [3.3.5 Hybrid Model Chatbots](#335-hybrid-model-chatbots)

    > [3.3.6 Voice Chatbots](#336-voice-chatbots)

  * [3.4 Turkish Chatbots](#34-turkish-chatbots)

    > [3.4.1 Related Works](#341-related-works)

    > [3.4.1.1 Turkish Venue Recommendation Chatbot](#3411-turkish-venue-recommendation-chatbot)

    > [3.4.1.2 Turkish Chatbot Developed for Urban Transportation](#3412-turkish-chatbot-developed-for-urban-transportation)

[4. Question Answer Systems](#4-qa-systems)

  * [4.1 Evaluation of Question Answer Systems](#41-evaluation-of-qa-systems)

[5. Conclusion](#5-conclusion)

[References](#references)

***
***

# Abstract

It is a well-known fact that with the artificial intelligence becoming a big part into our lives, studies in 
this field have increased and developed. One of the areas where artificial intelligence approaches 
analytically and processes language processing processes is the chatbot. Due to the chat robot, users 
can easily access the data they want without any human intervention. The chatbot, which is used in 
various fields such as health, marketing, customer service, and sales, helps businesses save time and 
money. Our aim in this project is to develop a chatbot for Çankaya University, so that users can get 
information about departments, access to university academic staff, transportation to campus, 
internship reports, department courses, scholarship opportunities and registration fees. The data set to 
be used in the project will be taken from the Çankaya University website and will be based on 
frequently asked questions. Unlike other chatbots, questions and answers will be processed in Turkish 
language. We aim to provide users with consultancy about our university and to have information 
instantly accessible with our chatbot.

Keywords: Natural Language Processing, Artificial Intelligence, Machine Learning, Chatbot

# Öz

Yapay zekanın hayatımızda büyük bir role sahip olmasıyla bu alanda yapılan çalışmaların arttığı ve 
geliştiği bilinen bir gerçektir. Yapay zekanın çözümsel yaklaştığı ve dil işleme süreçlerini işlediği 
alanlardan biri de sohbet robotudur. Sohbet robotu sayesinde kullanıcılar herhangi bir insan 
müdahalesi bulunmadan kolay bir şekilde istedikleri verilere erişebilmektedir. Sağlık, pazarlama, 
müşteri hizmetleri, satış gibi çeşitli alanlarda kullanılan sohbet robotu, işletmelere zaman ve paradan 
tasarruf etmesini sağlamaktadır. Bu projede amacımız Çankaya Üniversitesi için bir sohbet robotu 
geliştirmek bu sayede kullanıcıların bölümler hakkında bilgi alması, üniversite akademik kadrosuna 
erişim, kampüse ulaşım, staj raporları, bölüm dersleri, burs imkanları ve kayıt ücretleri gibi çeşitli 
sorulara anında cevap alabilmesidir. Projede kullanılacak olan veri seti Çankaya Üniversitesi web 
sitesinden alınacak olup sıkça sorulan sorular baz alınacaktır. Diğer sohbet robotlarından farklı olarak 
sorular ve verilen cevaplar Türkçe dilinde işlenecektir. Bu sohbet robotu sayesinde kullanıcılara 
üniversitemizle alakalı danışmanlık sağlayabilmek ve bilgilerin anında erişilebilir olmasını 
hedefliyoruz.

Anahtar Kelimeler: Doğal Dil İşlemesi, Yapay Zeka, Makine Öğrenmesi, Sohbet Robotu

# 1. Introduction

In our century artificial intelligence (AI) has become an important part in our lives with the increasing 
number of population and rapidly developing technology. As the interest in these fields increases due 
to the developing technology, artificial intelligence continues to branch out and make people's lives 
easier day by day. One of the AI branch is machine learning which focuses on using data and 
algorithms to mimic how people learn, thereby increasing its accuracy [1]. And the other branch of 
computer science and AI is Natural language processing (NLP) which involved with enabling 
computers to comprehend spoken and written words in a manner similar to that of humans [1].
The aim of this study is to combining these branches and developing a Turkish Chatbot for 
Çankaya University to help people. By using NLP this computer program will simulate and processes 
human written conversation. The benefit of this Chatbot will be that it understands and responds in 
Turkish language.

# 2. Natural Language Processing (NLP)
  * ## 2.1 What is NLP?
    Natural Language Processing (NLP) is a sub-branch of artificial intelligence (AI) and linguistics 
    created to ensure that the input given by the human, is understood in order to provide communication 
    between the human and the machine. 
    Some of Usage Areas of NLP are given below:

    • Sentiment Analysis

    • Text Classification

    • Question Answering

    • Chatbots & Virtual Assistants

    • Text Extraction

    • Machine Translation

    • Text Summarization

    • Market Intelligence

    • Auto Correct & Spell Checking

    • Web Searching

    • Intent Classification

    • Urgency Detection

    • Speech Recognition

    • Argument Aggregation

    • Making Time Plot Using Temporal Logic

    Using high-power models in NLP, much more human-like outputs (writing poetry, writing 
    texts, writing stories, etc.) and even works of art can produced.
    NLP consists of two main topics which are Natural Language Understanding (NLU) and 
    Natural Language Generation (NLG).[6] [7]

      > ### 2.1.1 Natural-Language Understanding (NLU)

      NLU is a sub-branch of artificial intelligence that deals with the reading and understanding of natural 
      language by the machine. The machine is intended to understand the user by using human language 
      (natural language such as English, Turkish, French etc.) without the user knowing a programming 
      language.

      > ### 2.1.2 Natural Language Generation (NLG)

      NLG is a sub-branch of artificial intelligence and natural language processing that translates computer 
      language into natural language by following grammar and spelling rules. While NLG is used to 
      generate language formats, NLU splits given sentences into data. So, NLG and NLU work in exact 
      opposite ways.[8]

  * ## 2.2 NLP Techniques

    The history of NLP dates back to the Second World War. One of the first NLP models was the Turing 
    Machine created by Alan Turing. 

    Inputs are transformed into data by going through all or more of the following pre-processing 
    steps.[9][10]

    • Sentiment Analysis 

    • Tokenization

    • Stop word removal

    • Keyword Extraction

    • Stemming 

    • Lemmatization

    • Part-of-speech (POS) tagging

    • Named Entity Recognition

      > ### 2.2.1 Sentiment Analysis

      Sentiment Analysis determines whether the sentence is positive, negative or neutral in meaning.

      “This chatbot app is ineffectual.” - Negative Sentence

      “This chatbot app works, I guess.” - Neutral Sentence

      “This chatbot app is great, it works perfectly.” - Positive Sentence

      > ### 2.2.2 Tokenization

      Tokenization implies the process of divide sentences into words (tokens). 

      Text: “When can I start my internship?”

      Tokens: {when, can, I, start, my, internship}

      > ### 2.2.3 Stop Word Removal

      It is the method we use for words that are not predicted to have much meaning in the texts. These 
      words mean almost nothing on their own. The text is cleaned by removing the words that are 
      ineffective in our texts.[11]

      Some stop words for Turkish language are “bazı”, “bu”, “de”.

      Some stop words for English language are “the”, “a”, “an”.

      > ### 2.2.4 Keyword Extraction

      Keyword extraction is a method to extract the significant word (keyword) using AI and machine 
      learning. 

      Text: “When can I start my internship?”

      Keywords: “start”, “internship”

      > ### 2.2.5 Stemming

      Stemming is used to remove postfixes and prefixes to reach the root of the word which is the main 
      meaning part of a word.[12]

      List of Words: “Affection, Affects, Affecting, Affected, Affecting” 

      Root Word: “Affect”

      List of Words: “Çiçekçi, Çiçeğe, Çiçeği, Çiçekte, Çiçekten”

      Root Word: “Çiçek”

      > ### 2.2.6 Lemmatization

      Lemmatization is used to group different forms of a word that means the same thing. So, 
      lemmatization can group words. Lemmatization offers more context than stemming to machine.[13]

      List of Words: “am, is, are, be”

      Lemma: “be”

      > ### 2.2.7 POS Tagging

      POS Tagging is used to define the type of each word separately.

      Sentence: “When can I start my internship?”

      Part of Speech: “Question adverb, auxiliary verb, personal pronoun, verb, possessive 
      adjective, noun”

      > ### 2.2.8 Named Entity Recognition

      Named entity is a method that marks words such as place, person, organization etc. with a special 
      name.

      Sentence: “Where is Çankaya University?” 

      Tags: [{University: Çankaya University}]

   Some NLP systems may use predetermined rules to decide. Such systems are called rule-based NLP 
   systems. These systems must have very large and widely defined datasets and rules to perform 
   complex tasks. 
   Some NLP systems, on the other hand, work together with the machine learning discipline of artificial 
   intelligence and work based on a number of models and the method of training those models. These 
   systems are called model-based systems. BERT [14], RoBERTa [15], GPT-2[16] and GPT-3[17], which 
   are powerful and frequently used, can be given as examples of these models.

# 3. Chatbots

  * ## 3.1 What is Chatbot?

    A chatbot, a combination of the words “chat” and “robot”, is a human-computer communication 
    system based on Artificial intelligence. In this communication, the computer is a system operating in 
    many fields, customized to do a specific job, such as answering questions directed to it by imitating 
    human speech, getting information from its user, or giving information to its user. [25] [11] [29]
    One of the most popular topic in artificial intelligence is computers' communication with 
    humans in a natural language. (i.e. chatbot)
    Expectation from a good artificial intelligence chatbot, which uses advanced machine learning 
    algorithm and techniques of natural language processing, is to understand and interpret the sentence 
    from its user's input firstly as words, then as a sentence, and finally at the semantic level. Thus, the 
    user's intent can be detected more accurately. If machine learning and techniques of natural language 
    processing do not use, then chatbot can respond incorrectly, especially in extreme cases like very 
    complex sentences which ultimately causes failed human-computer communication. [23]
    Chatbots must fulfil the qualifications where they work, they must have the knowledge of their 
    working domains just like humans.
    Chatbots are very user-friendly and time savers. Users do not have to waste time in queues 
    waiting to get service. In addition, chatbots may be responding faster than humans and are available 
    for 7/24. Chatbot-using institutions and organizations expenditures decrease because of the less 
    requirement of manpower. With the advantages of chatbot usage, its usage is increasing day by day. 
    According to the 2022 Intercom Chatbot Trends Report, chatbots are mostly used on sales teams. 
    However, chatbots are also used very significantly among marketing, customer services, customer 
    supports, hiring, and feedback teams. [20] [21] [22]

  * ## 3.2 History of Chatbot

    Chatbot, which is a trend nowadays, is based on the question “Can Machines Think?” by Alan Turing 
    in 1950. According to Turing's paper The Imitation Game which was published on 19 October 1950 in 
    the philosophy journal Mind's 236th volume, computers can imitate humans, even think like humans, 
    and humans cannot accept this fact easily. [26] Alan Turing also suggested a concept called Turing 
    Test. Turing Test is a criterion that can be passed when a human and a computer communicate if the 
    human cannot understand the responder is whether human or not. [23] [11]
    The first concrete example of chatbot history is Eliza, the work of MIT Professor Joseph 
    Weizenbaum in 1966. Eliza was basically created to imitate a psychotherapist. Eliza, which is 
    completely away from artificial intelligence, machine learning, and natural language processing 
    methods, responded to the input sentence according to the words in the user's input, in accordance with 
    its working principle and rules. [27] [11]
    After ELIZA, chatbot development continued. In 1972, Stanford University psychiatrist 
    Kenneth Colby created PARRY, a bot masquerading as a paranoid schizophrenic. Parry, who has 
    many similarities with Eliza in terms of working principles, came together on ARPANET at the ICOC 
    conference in 1973 and as a result, it was observed that both chatbots could not behave like human 
    beings because they were deprived of artificial intelligence. [28]
    Although there were a lot of variations of chatbots, one of the most popular was A.L.I.C.E. 
    (Artificial Linguistic Internet Computer Entity). Alice was a famous chatbot that used rule-based 
    pattern-matching methods, nevertheless, it became popular and even affected popular culture.
    At the start of the 21st century, big technology companies started to invest more in chatbots. 
    Microsoft published SmartChild which is now called the pioneer of the nowadays virtual assistant. As 
    the year passed by, hardware technologies like GPU advanced which ultimately caused Neural 
    Network based Artificial Intelligent to rise. These improvements ultimately caused big technology 
    companies to create virtual assistants.
    These assistants were chatbots with the ability to make daily life easier and understand their 
    user's preferences to recommend according to them.
    Siri, Alexa, Cortana, and Google Assistant are modern life's most famous virtual assistants that 
    were created by Apple, Amazon, Microsoft, and Google respectively. These assistants uses advanced 
    NLP techniques with extensive language support, they use big data and advanced Natural Language 
    Generation techniques. Besides that, in order to recommend its user, they might use advanced 
    Reinforced Learning, and Pattern Matching techniques to make a correct recommendation. [29] [33] 
    [34]
    OpenAI is a research organization that aims to promote and develop friendly artificial intelligence in a responsible way. The organization was 
    founded in 2015 by a group of high-profile tech entrepreneurs, including Elon Musk and Sam Altman, with the goal of advancing AI research in a way 
    that benefits humanity as a whole.
    As for GPT-3, it is a state-of-the-art language processing artificial intelligence developed by OpenAI. It has the ability to generate human-like 
    text and can be fine-tuned for a variety of language tasks, such as translation, summarization, and question answering. GPT-3 works by predicting the 
    next word in a sequence based on the words that come before it. It does this using a combination of machine learning techniques, including deep 
    learning, which involves training a large neural network on a large dataset. The neural network is able to learn patterns and relationships in the 
    data, which it can then use to generate text that is similar to human writing.

  * ## 3.3 Chatbot Methods

    > ### 3.3.1 Menu/Button Based Chatbots

    * It is the most basic chatbot, but the slowest in understanding what its user wants.
    * In order to better understand the user, it provides options for the user to choose from.
    * Although it is sufficient to answer 80% of the support queries of institutions or organizations, it will 
    be quite insufficient in a scenario where there is a lot of data.

    > ### 3.3.2 Rule-Based Chatbots (Linguistic Based)

    * If the questions that may come from the user can be predicted, a rule base is created. This rule base 
    proceeds according to the category from the user as if this has arrived.
    * Many rules should be specified such as sentence structure, word structure, synonyms of words. [21]

    > ### 3.3.3 Keyword Recognition-Based Chatbots

    * It creates the response to be given to the user by specifying a customized keyword in the sentence 
    from the user. 
    * It, which has basic artificial intelligence and NLP techniques, has difficulty in finding a response to 
    similar sentences.
    * In addition to all these, in case of keyword recognition-based is insufficient, it can also provide 
    services for situations that it cannot make sense of by using menu/button-based.

    > ### 3.3.4 Machine Learning Chatbots

    * It can store data from users and learn by itself, thanks to artificial intelligence and machine learning 
    tools, as a result of communication according to what they ask and how they ask.

    > ### 3.3.5 Hybrid Model Chatbots

    * It combines a rule-based chatbot and an ML-based chatbot.
    * It may counteract the shortcoming of ML-based chatbots by performing continuous discussion flows 
    and overcome the restriction of rule-based chatbots by answering the users' questions outside of the 
    patterns [3].

    > ### 3.3.6 Voice Chatbots

    * It has been developed to provide the user with the convenience of communicating by speaking aloud 
    instead of typing.
    * It can perform speech recognition based on NLP. In other words, analogue audio signals coming 
    from the user can be converted to digital and made meaningful.

  * ## 3.4 Turkish Chatbots

    The grammatical construction of the language which will be used in chatbots, is very important. 
    Difficulty and strategy to create chatbot can vary between languages. 
    Creating a Turkish Chatbot poses a challenge due to the general Turkish language structure 
    and syntax. It is difficult to create the morphological structure of Turkish, which is an agglutinative 
    language. Although there are many studies on chatbot, studies which is specific to the Turkish 
    language are fewer than European languages. In addition to that, datasets are also fewer in Turkish 
    Language. Because of this lack of dataset and technical literature problem which is essential for NLP 
    and Machine Learning, difficulties can be encountered in the Turkish chatbot development. [30]
    Some studies used for Turkish NLP applications are listed below. [31] [32]

    • Zemberek 

    • Kemal Oflazer's command line parser

    • Olcay Taner Yıldız's NLP Toolkit

    • Haşim Sak's morphological parser and disambiguator.

    • Çağrı Çöltekin's TRmorph.

    • Ali Ok's trnltk-java

    • ITU Turkish NLP pipeline

    • TS Corpus provides variety of Turkish linguistic corpora and online NLP tools.

    • Harun Reşit Zafer's nuve

    • Deniz Yüret's deasciifier and disambiguator.

    • Odtü-Sabancı Tree-bank

    • Weka, Open-NLP, NLTK, Stanford NLP and many recent Neural Network based tools 
    (TensorFlow, Pytorch etc.) can be trained for Turkish.

    • GPT-3 and GPT-4 are large-scale language models that have been developed by OpenAI. These models use deep learning techniques to generate human- 
    like text in response to given prompts. While these models have been primarily trained on English data, there is growing interest in adapting them 
    to other languages, including Turkish.

      Also the graphic which is in below shows that GPT-4 3-shot accuracy on MMLU across languages. [39]

     ![GPT-4 3-shot accuracy on MMLU across languages Diagram(1)](https://user-images.githubusercontent.com/90690325/229222857-526eba44-be79-4daf-a713-83a0cd5d7b35.png)

     • BERT (Bidirectional Encoder Representations from Transformers) is a pre-trained language model that has been shown to perform exceptionally well in various natural language processing (NLP) tasks, such as text classification, question-answering, and named entity recognition. It has also been used as a base for building chatbots in different languages, including Turkish.

      A BERT-based Turkish chatbot involves training a BERT model on a Turkish-specific dataset using transfer learning, which involves updating the pre-trained BERT model with task-specific information. The fine-tuned BERT model can then be used in a chatbot pipeline that includes intent classification, entity extraction, dialogue management, and response generation. [40][41]

      The BERT pipeline for a Turkish chatbot typically involves the following steps:

     1.	Data Collection and Preprocessing: Collect a dataset of Turkish text and preprocess it by cleaning and normalizing the text, removing stop words, and stemming or lemmatizing the words. This step is essential to ensure that the input data is standardized and can be effectively used to train the BERT model.

     2.	BERT Training: Train a BERT model using the preprocessed data. The model can be trained using unsupervised or supervised learning techniques depending on the availability of labeled data.

     3.	Intent Classification: Once the BERT model is trained, it can be used for intent classification. This step involves identifying the intent of the user's message, i.e., what the user is trying to accomplish. A classifier can be used that takes the BERT embeddings as input and outputs the intent label.

     4.	Entity Extraction: After identifying the intent, the chatbot needs to extract any relevant entities from the user's message. This step can be done using Named Entity Recognition (NER) techniques.

     5.	Dialogue Management: Once the intent and entities are identified, the chatbot needs to decide what to say next. This is where dialogue management comes in. The chatbot needs to be programmed with a set of rules or a decision tree to determine the appropriate response to the user's message.

     6.	Response Generation: Finally, the chatbot needs to generate a response based on the rules or decision tree in the previous step. The response can be generated using a pre-defined template or by generating natural language text using a language model.

    > ### 3.4.1 Related Works

    > ### 3.4.1.1 Turkish Venue Recommendation Chatbot

    This study contains venue recommendation chatbot application for users on both Android and iOS 
    platforms [4]. It uses Seq2Seq learning method for proposed approach and Dialogflow framework 
    which is used to build natural language comprehension and conversation management features.

    > ### 3.4.1.2 Turkish Chatbot Developed for Urban Transportation

    This study contains a chatbot for users to help urban transportation service (sample bus transportation 
    lines) of Aydın. It is a rule-based chatbot having morphophonological analysis[ 5]. This chatbot can 
    handle dialogues either vocally or textually with its speech-to-text and text-to-speech capabilities. It 
    attempts to respond to each input question by looking up in a list of candidate informative sentences. 
    The appropriate answer sentence for a given question is determined by looking up in the appropriate 
    list of informative sentences.

# 4. Question Answer Systems

The development of question answering (QA) systems is motivated by the desire to create more natural and efficient ways for people to interact with computers and access information. QA systems aim to provide a more user-friendly alternative to keyword-based search engines by allowing users to ask natural language questions and receive concise and accurate answers using information retrieval (IR). Some approaches to QA systems include Rule-based systems, Template-based systems and machine learning-based systems.[35][36]

* Rule-based question answering (QA) systems rely on a previously defined set of rules to match questions to their corresponding answers. In specific domains, rule-based systems can be highly effective as they can be developed with a high degree of accuracy. However, their effectiveness is limited by the complexity of the rules and the difficulty in creating rules that can account for all possible variations of a question. Furthermore, rule-based systems lack flexibility and cannot easily adapt to new knowledge sources or changes in the domain, which can render them ineffective in dynamic environments.

* Template-based QA systems use pre-defined question templates to identify the relevant parts of the question and match them to answers in a knowledge base. These templates are created to cover specific question formats that are common in the domain. Template-based systems are generally simpler and more straightforward than rule-based systems, but they can be limited by the number of templates available and their ability to handle variations in the question format. Moreover, it can be said that rule-based systems are mostly more flexible than template-based systems since they can be restricted by their complexity.

* Machine learning-based QA systems implement statistical and machine learning techniques to identify patterns in data and generate answers to questions. These systems offer greater flexibility and adaptability compared to rule-based and template-based systems, as they can continuously learn from new data and enhance their performance over time. Furthermore, machine learning-based systems can handle a broader range of question types and variations, as they do not rely on pre-defined rules or templates. Nevertheless, these systems may be constrained by the quality and quantity of training data, and the complexity of machine learning models can make them more challenging to interpret and debug.

QA systems can also be divided into two groups based on their domains as open domain QA systems and close domain QA systems. An open domain QA system can answer questions on a wide range of topics or domains while close domain QA systems are designed to answer questions for a specific domain or topic. Thus, open-domain QA systems are more flexible and can handle a wider range of question types and domains. Open-domain QA systems use natural language processing (NLP) and machine learning techniques to understand meaning of questions to generate a sensible answer. This type of systems use large amount of unstructured or semi-structured of data, such as Wikipedia.[37]

* ## 4.1 Evaluation of Question Answer Systems

Although there are great developments in QA systems, evaluation is a must to see real growth, accuracy and efficiency of the system. 

* Accuracy is a measure for the percentages of questions that system answers correctly.   
* Precision shows the percentage of true answers.  
* Recall shows the percentage of correct answers that the system provides out of all possible correct answers.  
* F1 score is a metric that combines precision and recall into a single score and is often used as a more balanced measure of system performance than accuracy by itself. It is calculated using recall and precision values.
* Mean Reciprocal Rank (MRR) points out the average rank of the correct answer among all the possible answers generated by the system. A lower rank indicates better performance, and MRR can be a useful metric for evaluating systems that generate multiple possible answers. 
* Mean Average Precision (MAP): This is a more complex metric that takes into account the precision and recall of the system across multiple queries and can be useful for evaluating systems that need to perform well across a range of different question types.[38]
* Human Performance is a metric compares the performance of the QA system to that of human experts and can be a useful benchmark for evaluating the overall quality of the system's answers.

# 5. Conclusion

Our goal is to build a chatbot for Çankaya University domain and give users satisfying answers and 
direct them where they want to look. The way they communicate with our Chatbot is going to be 
similar how we communicate with each other. We also want to understand the constraints of 
developing a chatbot in Turkish language. We will compare our chatbot with English Chatbots to see 
how well our chatbot performs and will improve the language detection of our chatbot to give users 
the best experience.

# References

[1] https://www.ibm.com/cloud/learn/machine-learning

[2] https://www.ibm.com/cloud/learn/natural-language-processing

[3] Wookjae Maeng and Joonhwan Lee. 2021. Designing a Chatbot for Survivors of Sexual 
Violence: Exploratory Study for Hybrid Approach Combining Rule-based Chatbot and ML-based 
Chatbot. In Asian CHI Symposium 2021 (Asian CHI Symposium 2021). Association for Computing 
Machinery, New York, NY, USA, 160–166.

[4] Toprak, Gorkem, and Jawad Rasheed. "Machine Learning based Natural Language Processing 
for Turkish Venue Recommendation Chatbot Application." Avrupa Bilim ve Teknoloji Dergisi 38 
(2022): 501-506.

[5] SOYGAZI, Fatih, Yılmaz KILIÇASLAN, and Bülent DEMIR. "A TURKISH CHATBOT 
DEVELOPED FOR URBAN TRANSPORTATION." Theory and Research in Engineering (2022).

[6] https://www.qualtrics.com/uk/experience-management/customer/natural-languagegeneration/?rid=ip&prevsite=en&newsite=uk&geo=TR&geomatch=uk

[7] https://www.techtarget.com/searchenterpriseai/definition/natural-language-understandingNLU

[8] GÜVENÇ Betül, “MACHINE LEARNING METHODS IN NATURAL LANGUAGE 
PROCESSING” (2013)

[9] https://www.oracle.com/artificial-intelligence/what-is-natural-language-processing/

[10] https://monkeylearn.com/blog/natural-language-processing-techniques/

[11] DURAK Üsame, “PEKİŞTİRMELİ ÖĞRENME VE DERİN ÖĞRENME İLE DİYALOG 
BOTLARININ GELİŞTİRİLMESİ” (2022)

[12] https://www.analyticssteps.com/blogs/7-natural-language-processing-techniques-extractinginformation

[13] https://www.engati.com/glossary/lemmatization#:~:text=compared%20to%20lemmatization.-
,Why%20is%20Lemmatization%20important%3F,far%20more%20accurate%20than%20stemming.

[14] https://arxiv.org/abs/1810.04805

[15] https://arxiv.org/abs/1907.11692

[16] https://cdn.openai.com/better-languagemodels/language_models_are_unsupervised_multitask_learners.pdf

[17] https://arxiv.org/abs/2005.14165

[18] https://www.engati.com/blog/types-of-chatbots-and-their-applications

[19] https://www.revechat.com/blog/what-is-a-chatbot/#what_chatbot

[20] https://www.tidio.com/blog/what-is-a-chatbot/

[21] https://www.sendinblue.com/blog/what-is-chatbot/

[22] https://www.intercom.com/blog/the-state-of-chatbots/

[23] Say, Cem. 50 Soruda Yapay Zeka. İstanbul: Bilim ve Gelecek Kitaplığı, 2019.

[24] https://marutitech.com/chatbots-work-guide-chatbot-architecture/

[25] Çiftçi Recep, “SMART CHATBOTS” (2018)

[26] Turing, A. M. (1950). Computing Machinery And Intelligence. Mind, LIX(236), 433–460 
https://academic.oup.com/mind/article/LIX/236/433/986238

[27] Weizenbaum, J. (1966). ELIZA---a computer program for the study of natural language 
communication between man and machine. Communications of the ACM, 9(1), 36–45. 
https://dl.acm.org/doi/10.1145/365153.365168

[28] Hutapea, Andrew, “CHATBOT: Architecture, Design, & Development” (2017)

[29] Adamopoulou, Eleni and Moussiades, Lefteris. “An Overview of Chatbot Technology”

[30] Utkan, Elifnaz and Kınasakal, Ozan. “A Turkish Chatbot For Administrative Inquiries in 
Bogazici University” (2018)

[31] Zemberek-NLP. https://github.com/ahmetaa/zemberek-nlp

[32] ITU Turkish Natural Language Processing Pipeline. http://tools.nlp.itu.edu.tr

[33] https://www.engati.com/blog/history-of-chatbots

[34] https://onlim.com/en/the-history-of-chatbots/

[35] https://hellonesh.io/question-answering-system-the-next-search-frontier#:~:text=Closed%20domain%20systems%20answer%20the,ontologies%20and%20broad%20unrestricted%20knowledge

[36] http://ai.stanford.edu/blog/answering-complex-questions/

[37] https://www.deepset.ai/blog/metrics-to-evaluate-a-question-answering-system

[38] https://medium.com/swlh/rank-aware-recsys-evaluation-metrics-5191bba16832

[39] https://openai.com/research/gpt-4

[40] https://towardsdatascience.com/language-understanding-with-bert-c17a453ada1a

[41] https://huggingface.co/savasy/bert-base-turkish-squad
***
***
[If you want to see our detailed Literature Review, you can click on here! ](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Turkish-ChatBot-System-for-Cankaya-University-using-Artificial-Intelligence/files/9993179/Turkish_Chatbot_System_5.5.pdf)
***
***
