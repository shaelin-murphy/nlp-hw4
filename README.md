# NLP HW4

Please find the homework assignment instructions [here](https://docs.google.com/document/d/1K8s_Ecms0cIqRO1PKPFs2bfFVFfZpc1nFoEhtxRlCaM/edit?tab=t.vzzfyyxeyrok).

## Part 1

1. Greedy search outputs:
- Rick grew up in a troubled household. He was a high school dropout, and he was a high school dropout. He was a high school dropout. He was a high school dropout. He was a high school dropout
- Laverne needs to prepare something for her friend's party.
"I'm not going to be able to do that," she says. "I'm not going to be able to do that. I'm not going to be able to do that.
-  Sarah had been dreaming of visiting Europe for years.
"I was so excited to see the world, but I was also so scared of what I was going to see," she said.
"I was so scared of what I was
- Gina was worried the cookie dough in the tube would be gross.
"I was like, 'Oh my God, I'm going to have to eat this,'" she said. "I was like, 'I'm going to have to eat this.' I
- It was  my final performance in marching band. I was so happy to be back in the band. I was so happy to be back in the band. I was so happy to be back in the band. I was so happy to be back
- Jim found an old disposable camera in the bottom of his junk drawer. He took it out and took a picture of it. He took a picture of it and took a picture of it and took a picture of it and took a picture of it and took a picture of
- Ron started his new job as a landscaper today.
"I'm a big fan of the outdoors," he said. "I love the outdoors. I love the outdoors. I love the outdoors. I love the outdoors. I love the outdoors
- John and Billy became very skilled at beer pong. They were also very good at playing the piano.
"I was a little bit nervous about the music, but I was able to play it. I was able to play it for a while
- Caroline was a student in medical school. She was a member of the medical staff at the hospital. She was a member of the medical staff at the hospital. She was a member of the medical staff at the hospital. She was a member
- Trish hated the outdoors. She was a little bit of a outdoorsy person, but she was also a little bit of a outdoorsy person. She was a little bit of a outdoorsy person. She was a little bit

2. Free response about greedy search:
Greedy search always selects the single highest-probability token at each step. This means that greedy search does not consider how the sentence might flow in the longer term, and does not consider much context. The outputs here are kind of "boring" and a bit repetitive, getting stuck looping through the same phrases. 

3. Ancestral sampling outputs:
- Rick grew up in a troubled household. When he meets Amrita, Craig faces his toughest duel.
It's hard, you know, to discuss this.
Vanity Fair reviews Arena: Box Office Slump,' Crowd
- Laverne needs to prepare something for her friend's party. Either glucose or protein supplementation can make her need for her swimmers somewhat acceptable if ushered into the gym off-apoulpes. Ronaldo needs to pump out when he steps on pool swimmers and ensure
- Sarah had been dreaming of visiting Europe for years. Denisov's gaze drifted from Karp International Airport to him on a gurney. Laughing, Karp vice chairman Tie Lim said, "You close it out in the process." Karp
- Gina was worried the cookie dough in the tube would be gross. She did what Ned Slarbrandt would do for a child child, go to her and say she wants to sue Skippy there Flea.
She worked as a looker to avoid
- It was  my final performance in marching band. After that I lost quite a bit of time and kept staying in public. It was for him to decide when to come back, and that was what happened with My mother being killed more days ago.
- Jim found an old disposable camera in the bottom of his junk drawer. The F-22 was supposedly on display along with Amdt. 101 and Nos. 401 and 402 of Chainmail Control List No. 52-2, which must have been requested by a Vietnam Rec
- Ron started his new job as a landscaper today. I called David and asked him what he thought about this. He said it's not because he's disgusted with people anymore. "I mean, I never heard five knights bar their lord send a man
- John and Billy became very skilled at beer pong. Lee laughed with them and told them to get down here as well!" Jimmy agreed. Enjoyed their time with the character. Somehow, through humour or imagination, others would sit back and watch to see
- Caroline was a student in medical school.
In 1998, over a decade after she left hospital in Atlanta, she started her health care journey at Park Central High School, a reserve for students who had simply been unable to complete new medical
- Trish hated the outdoors. Manipulating our bodies to suppress the bad lives began a well-endowed cycle, carried by both good & ill. He bravely began to move to the high reaches of civilization. Studies reveal he

4. Free response about ancestral sampling: Ancestral sampling draws the next token by sampling from the entire probability distribution, including low-probability words. This makes the results more surprising and diverse than the responses in the greedy search. The drawback which can be seen in the samples is that the output becomes incoherent at points. 

## Part 2

6. Top-k decoding outputs:
- Rick grew up in a troubled household.
His father was a retired police officer who ran his own law enforcement agency. When his younger brother was killed in the line of duty, the family moved into the house that served as Dillard
- Laverne needs to prepare something for her friend's party.
"Don't ever allow anyone to go there and then you're gone," she laughs. "So do you. I didn't come for that, so you got it for your own life
- Sarah had been dreaming of visiting Europe for years. While she had no real idea what she was going to do with her life – she only knew that she had to travel with the baby, and would have to return to Norway. After she got home
- Gina was worried the cookie dough in the tube would be gross. "You always have to try new things and we thought you'd like us to look at it," said her mother. "But then they caught us putting too much sugar in it."
Advertisement
- It was  my final performance in marching band. The marching has some incredible power. And I've always wanted to get better with it, and that's what I learned in that band."
I'm glad to see some of my former band
- Jim found an old disposable camera in the bottom of his junk drawer. I can't imagine him not saying to himself 'I might use it later on this morning if I need to.' I thought 'I'll go and put it back, I know the best way I
- Ron started his new job as a landscaper today. "This was a year or so ago, when we had no water," said Loomis. "It's always been this hot, dry summer, and we haven't been able to get even
- John and Billy became very skilled at beer pong. The girls started their own company the week of my birth. This was followed by my dad becoming obsessed with winning competitions. Both my dad and I were the one winning the national championship at an international brewery
- Caroline was a student in medical school. She lived with her parents and a sister and brother in a small-town part of the state at the time.
That year, doctors say they found the girl's mother dead from a self
- Trish hated the outdoors. I would even like to see some indoor fire in it instead of the fireplace.
I never would have dreamed it was possible to play indoor sports again, let alone have kids. At that time

7. Free response about top-k decoding:
Top-k decoding restricts sampling to only the k most probable tokens. This balances exploration and control. My outputs show fewer bizarre shifts than ancestral sampling, but more creativity than the greedy search. Top-k avoids greedy’s repetitive loops by allowing alternative high-probability tokens, but it also prevents sampling’s incoherence by cutting off very low-probability words. When k =1 , greedy search is the same as top-k.

8. Top-p decoding outputs:
- Rick grew up in a troubled household.
She says when things get tough, she has to keep her composure. "I've never been really tough, I'm really smart," she says.
Rivers lost her mother last
- Laverne needs to prepare something for her friend's party. She said that 3 or 4 young people walk down or come up to her and say "I'm getting you a robe" or "Get him up now!" But he says it was the only robe
- Sarah had been dreaming of visiting Europe for years. "I remember that day with no further words from the woman I spent so much time with," Robert Graham wrote on her website. "I made plans for a call to see her in Paris and put
- Gina was worried the cookie dough in the tube would be gross. After using every single egg whites in her bowl for the last 24 hours, it was absolutely delicious. I cut the shape in half, and so she cut out four pairs of shorts and cut out a
- It was  my final performance in marching band. I was one of two 16-year-olds to get by in this war. I was the first teenage in my grade to get through a major national health exam. It was a social phenomenon.
- Jim found an old disposable camera in the bottom of his junk drawer. He kept an eye on it while the phone rang and the hallway in front of him began to screech. No one could find what he was looking for. At the corner of the room, at
- Ron started his new job as a landscaper today.
"I would imagine I wouldn't necessarily want to go out with you when the day is over," he said. "I'm here for you and I can't wait to get on with
- John and Billy became very skilled at beer pong. And people were attracted to the Wollertz party because they're cool. And people liked watching jazz guys make bands. It was good for us. And then we would get people who wanted to
- Caroline was a student in medical school.
Firefighters found several sacks of fuel for the home and machine tools, said spokesman Brad Goffman.
Citadel fire chief Mike Baddie said since Nov. 8, there
- Trish hated the outdoors. For her part, she loved driving, and loved riding the bike.
"It was different looking in a, you know, big green van," she says. "So I would ride it

9. Free response about top-p decoding:
Top-p decoding selects the smallest set of tokens whose cumulative probability exceeds p, then samples within that set. When the model is confident, the sampling space set is small, and when the distribution is uncertain, the set grows. My outputs show that top-p produces text that is more coherent than top-k and much less random than ancestral sampling. Unlike top-k, which always allows exactly k tokens, top-p avoids including extremely unlikely tokens. The outputs are smoother and more consistent. 

## Part 3

12. Values chosen for temperature and k:
Temperature: (0.7, 1.0, 1.3)
k values: (10, 50, 100)
13. Features chosen for qualitative measurement:
Coherence, repitition, creativity
14. Results:

Where ✔ means present, ~ means partially present, x means not present
+---------+-------+------------+-------------+-------------+
| Temp    |   k   | Coherence  | Repetition  | Creativity  |
+---------+-------+------------+-------------+-------------+
| 0.7     |  10   |     ✔      |     ✔       |      ~      |
| 0.7     |  50   |     ✔      |     ~       |      ✔      |
| 0.7     | 100   |     ~      |     ~       |      ✔      |
+---------+-------+------------+-------------+-------------+
| 1.0     |  10   |     ~      |     ✔       |      ~      |
| 1.0     |  50   |     ✔      |     ~       |      ✔      |
| 1.0     | 100   |     ~      |     ~       |      ✔      |
+---------+-------+------------+-------------+-------------+
| 1.3     |  10   |     ~      |     ✔       |      ~      |
| 1.3     |  50   |     ✔      |     ~       |      ✔      |
| 1.3     | 100   |     x      |     ~       |      ✔      |
+---------+-------+------------+-------------+-------------+


15. Outputs for best temperature x k combination: 
Temp = 1.0
k = 50

- Rick grew up in a troubled household. They married in their 50s, got a couple wives and kids and eventually moved into her flat near Oxford.

He'd read his father's novels and had trouble sleeping, but he said he
- Laverne needs to prepare something for her friend's party. He has other ideas.BELLE FAST was once a boy, his father as well as brother: he spent his college days in the gym and school as if he were a boy.
- Sarah had been dreaming of visiting Europe for years.

I remember him sitting in his chair, watching the sky through two windows as snow fell out from a thicket of thicket trees, covered by ice. He smiled as he thought, "
- Gina was worried the cookie dough in the tube would be gross. "I wasn't sure how we could cook it with cream and flour and then add flour without doing anything extra," she said during the hearing. She then went all-out during the trial, and
- It was  my final performance in marching band.The next time you're not looking at a big map that will help you spot a bad one, make sure you're not sitting on one. That's because the next time an item hits the
- Jim found an old disposable camera in the bottom of his junk drawer. He set it on the stove and set it on his kitchen counter. Then he turned the volume up and down and checked the back of the bag. He noticed that it was not one of the camera
- Ron started his new job as a landscaper today.

"It is going to be a lot of work," he says. "You want to be in the area so it's a bit of a job. But if it wasn't for the
- John and Billy became very skilled at beer pong. Billy has said of their involvement that in the first year they ran a bar, "We were always at a coffee shop on West 34th Avenue...we all got to make our own beer, we
- Caroline was a student in medical school. She did not attend any of her last class. She started out at the hospital at age 12, but was transferred to the medical school at 21, where she was given her first diagnosis. Her second
- Trish hated the outdoors.

He didn't want to live in a jungle with no humans, and she didn't want to live in a big tent filled with people.

In his mind, he was not prepared
