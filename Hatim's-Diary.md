### 16/02/2024 - lost in swimming

i  want to make a swimming system that feels amazing. the more i play my game the less i like how it feels. it might be because i've made a lot of changes to try to respond to playtest feedback that maybe now i've muddied the way it felt initially. it just kind of feels like nothing. at the same time han has shrunk the map in a way that feels like what's the point of making all this swimming system if there's basically no time to really play with it. not that it's something that i was opposed to or that he did behind my back or whatever but i feel like i've built a cage for myself that is made of the level and the swimming controls. 

![image](https://github.com/user-attachments/assets/056f5edc-119a-417b-a787-2d12bcedaa62)
ideas & suggestions

keep having the thought maybe the initial goal of restoring/fixing swimming games was too ambitious. or maybe i should stick back to my guns and make the game more sluggish and heavy. i went swimming on friday and i didn't learn anything. in mario 64 there's different sounds when you swim fast vs just mash the button and don't get far. 

things done recently:
+ drawing chapter 2 sprites and animations
+ added dialogue multiple bubbles staying on screen
+ quick turn around if hit swim backward button
+ choosing dialogue with singing joystick
+ dded rumble to singing & harmonizing
+ main act sounds
+ worked on song for chapter 2 
+ wrote chapter 2 dialogue

### 28/01/2024 - semester 2

a lot has been done since last update. this includes:
+ drawing plants and adding them*, with rustling animations and sounds.
+ giving npcs more different voices
+ drawing npc swimming animations
+ adding current objects to function as roadblocks
+ adding fish that flock together & that you can bump into
+ made a song for migration
+ added a dash**!
+ faster rotation when swimming fast
+ adding 2D sprite lights in the world for better signaling
+ adjusting the following teacher scene speed and lighting
+ adding other scenery things in world 1

*: right now this is the big thing giving me grief. having lots of plants (which looks great) makes the game run terribly on my computers. it runs fine on han's so i'm not suuuuper worried about it but i'd still like to find ways to better optimize it. i tried culling them with a trigger sphere but this causes big slowdowns when moving fast. so i dunno i wanna seek advice from a knowledgeable person soon.

**: han suggested this and i'm glad we added it. at first i was worried it was too "video-gamey" (i use this term a lot, i really should try finding a more specific term at some point to describe what i mean by it) but i think it looks not too out-of-place right now and really improves the movement. i honestly though haven't played the game with a controller in a while so i'm not sure how intuitive it is on that, but it feels great on keyboard and i'm using it all the time. faster turning also makes moving fast more rewarding.

re: polishing chapter 1 and what we're doing next. i think what we settled on now is starting to work on chapter 2, trying to cram as much work as possible in four or so weeks, and then reconvening and seeing what happens next. it looks very likely that we won't be able to work on chapter 3, but i think i've come to accept it. doing these 2 chapters feels like an ok compromise where maybe we don't tell the whole story quite yet (if ever) but still deliver a sizable chunks that i think delivers the idea of the story better -- i also feel like mechanically speaking chapter 3 doesn't have too much going on (from our planning) new that maybe it's okay to shelf it and give it more time in the future. chapter 2 however has a lot of new things and vibes that i feel excited to depict. i am feeling more and more like i wouldn't mind working on this after graduation and that's....scary.

my birthday is coming up (on february 7 :) ). for the first time in a very long time i'm organizing my own birthday party (which would also be the biggest one i've ever planned, the ones i did plan before were ~3 to 7 people). this feels like a really daunting and scary task (asking people to come to my birthday party, especially those i'm not super close to feels like the most embarassing thing in the world) but i think it could be a nice learning opportunity & challenge for me. also just fun i guess.

### 13/12/2024 - post winter showcase

just came out of winter showcase afterparty and feeling energized and depressed and i'm sure it's gonna be hard to sleep so i wanted to put some thoughts together. i haven't really spoken to han afterwards & i have strong urges to message him about all this but i got some "i don't want to think about thesis/need to take a break" vibes from him & just don't wanna be annoying so i'm fighting those urges and trying to pour the thoughts into writing this down.

first i should write some general updates about the project. we added the whole chapter 1 sequence: tutorialization, reading coralnet, meeting the teacher npc in the library then in the diner, following them to the edge, doing foreplay then main act then cuddle with them, and finally migrate. a lot of new additions that feel exciting to have.

showcase was a bit strange because our game right now (with only 1 out of 3 chapters) seems to take a while to play (took a couple playtesters an hour) so we didn't have a lot of players, but it felt very intense because the ones that did play spent so long on it. i feel happy that the game grabbed them enough that they stayed for that long despite the broken parts that were rearing their head, esp. one of them who said they don't have a lot of experience with games and thus felt really lost but I was still happy to see that they got through the whole thing with almost no helping input for me -- besides actually showing them how to get past bugged points of no return.

i feel a bit demoralized because collision and mesh issues have been rearing their head and causing me a lot of pain frustration for a while and they kind of came to a peak during showcase, and i feel bad that i wasn't able to work on fixing them because we had so much content to add. i also feel a massive amount of brainfog and anxiety everytime i think about them because physics stuff feels like a strange black box that i can never fully understand. but hopefully it doesn't have to be like that once i actually take the time for it. i plan to try to meet with either lee or ty & mut or bennett or somebody else to try to diagnose my problems & offer some guidance but not before i make the attempt of going back into it and trying to fix it myself which i do feel excited about to some extent. mut told me about this physics function that i was unaware of that may prove very useful. i'm also of the mind that it's ok if we just.... let the player respawn..... but i do also kind of imagine it would be annoying and frustrating to be swimming and never allowing yourself to go full speed because you're always scared of clipping out and losing some progress or skipping important parts. but it's also kind of fun to clip out and part of me wants to preserve that somehow. maybe leaning more into that for the migration scenes? i dunno.

the other main issues were mostly signaling stuff -- a lot of things could be clearer or better worded (for example how i wrote ADJACENT notes instead of notes ACROSS). the world also is very empty and i feel excited about the idea of a fuller world/anxious to work on that, but i also feel that it's okay to have that be more of an organic process while we work on the project rather than completely beautifying world 1 and kind of getting lost in it, especially when i think about the writing process for random npcs and how it's hard to do a lot of them at once. it's also a thing i worry about  a lot but also not something that necessarily came up much in playtest. i really want to add fishes and things that rustle/make noise ASAP tho, make the world more alive and interactive. i also really wanna have some music in soon. and i'd like us to get the pause screen and get that as well as maybe other misc. systems like that locked in soon, don't wanna let it fall off the wayside and have it be a problem again towards the end of spring.

things that feel encouraging/happy/surprising: people did start to get the hang of swimming to the point that the teacher follow scene always felt too slow. they also got the hang of singing (a bit later than i wish tho but eventually yes). they liked the writing. the main act scene is pretty much perfect imo (aside from i guess needing sound & body models). migration scene i think looks great*.

*: tho i'm not sure yet how to handle fall off well, do i just let them respawn? or do i force them back on track? add invisible walls? make path more windy and able to retrack? change path procedurally? just black out and move on if u stray too far? make the swimmers more noticeable/less fog? 

i also worry because we spoke about putting the game on steam and potentially selling it for money, but we have some ripped assets which would make that more complicated. they do look cool in the game but i'm also wondering: what does it mean for us to have them esp. when we don't really say anything about them. should we lean more into it and bring it to the Water Level in Games ideas and kind of bring it to the forefront? do we need to even say something about it? i know i said in my plundercore lecture that it's ok and valid to use them just because they're out there, but i also a more complicated question when it comes to a project of this scale... oikospiel does it but it's a game that is ABOUT all that. something to talk about with winnie & han.

i'm not sure how much writing this helped because maybe i feel even more excited now but i couldn't not do it. when we were working on growth spurt there was a point where we were near the end and getting tired and i still really wanted to keep working on stuff but i was basically made to understand by my teammates and maybe some of it was in my head but the point was that they wouldn't like if i did keep working because they weren't willing to do the same and if i did and they didn't it would be unbalanced and weird which is understandable i guess but i hope we don't have something similar going because i really do wanna keep working on this but i also want han to be able to take a break if he wants to, but also i feel like our duo dynamic is such that it wouldn't be a problem so i think everything will be happy and good in the end.


### 02/12/2024 - crunch

woah haven't posted in a while! now i am posting

things that are new are that we made a macro for chapter 1 (drafted chapter 2 story), i drew a bunch of NPCs including the first sex partner, dialogue bubbles, wrote dialogue for chapter 1, added swimming sounds, made a new npc singing style where they respond to what you're singing, and i just started working on tutorializing. we're trying to have a mostly complete version of chapter 1 (out of 3 minus intro and end) for winter showcase. we also got ourselves an external advisor.

content-wise we've introduced "coralnet" which appear in libraries and are things that the swimmers use to exchange thoughts anonymously, kind of like a early/pre-internet bulletin board, very much inspired by the internet as depicted in _birds of maine_. it's sort of the first thing you encounter in the world for a few reasons -- to depict a kind of depressed & withdrawn protagonist that spends most of their time in the library, & to tutorialize harmonizing/initiating dialogue in a way that'd be less complex than with an NPC. i also want to depict a certain intimate/anything-goes vibe that would introduce the player also to what people have been thinking about sex without having them directly tell the player as NPCs. i've been thinking maybe it'd be overwhelming to just give the player access to a bunch of text so early on but i think it can be controlled by making sure they don't have to spend too much time there before progressing story and also keeping them fairly concise. 

we're starting to have more "things" in the game and it feels exciting again. han made some rly great 3D models of the world and our characters.

i have some thoughts about the interactions with the first sex partner and how i've drawn from my experiences & ideas but maybe i'll save those for later on i've been working on my computer a lot today and i feel a little sick.

recently i took this uquiz called something like "what emotions drives your art". i didn't take it very seriously ofc but then i shared it with my friends and most of them got "love" while i got "alienation" (everyone else that got another sort of sad emotion was non-white/american -- interesting). i've been thinking about that. after the novelty of being in this new environment and with new people (grad school/new york) has worn off i guess i've realized i still feel very alienated from most of my peers and even from people i thought were very cool and that i admired for a while and this is a funny very on the nose reminder of it. i have a lot of different explanations for it that i don't want to get into here but i think at the crux of it there may be some sort of essential thing that just makes me reticent to relate to others somehow unless they're extremely similar to me but also only in the ways that i would like them to be. i'm jughead i don't fit in i don't want to fit in etc. i wonder if it'll always be like this. often just being around anyone just makes me cringe for no reason. the uquiz is kind of right that everything i make kind of ends up being about that. i'm trying really hard to not be an antisocial megalomaniac but it's hard. i really just want to be liked and happy.

![npcs](https://github.com/user-attachments/assets/42a62883-d83e-4cc2-9cd5-beb1a9f385f3)

![image](https://github.com/user-attachments/assets/6cf6bf11-c4ec-444d-9cf7-eceec3e4723a)


### 14/11/2024 - sex AI

i spent a while working on an AI for the sex partner. it works now. yay! the values are all messed up and it needs a lot of design and tuning but the logic is there. basically there are a bunch of different states it goes through (follow player, run from player, wander, etc.) and depending on several meters (distance between sex organ heads, entanglement value, speed of player head) it changes to certain states or changes in intensity according to a flowchart i drew on some paper.

i also finished for now working on the protagonist overworld sprite animations and i put them in, and i think they look pretty good so i'm happy.

https://github.com/user-attachments/assets/f7b4924c-20ee-4897-9f78-2ccb89677d7c

https://github.com/user-attachments/assets/94400825-0dea-4b51-9da4-45e473b57edb

wow! you can upload videos here. i wasn't sure if i could. cool.

today during class one of our professors said that our feedback for the semester + progress status was sent to our email and to "take some time to read it while we set up for presentation". our feedback was okay though i don't feel like i learnt anything new from it but it felt like a very weird moment i guess on behalf of my classmates because idk just kind of a weird vibe having them read it when some of them got orange/red lights and just continuing with class normally which also kind of ruined the vibe for the presentators i think it would've made a lot more sense to send it like 24 hours before and let people digest it instead of creating this very awkward moment for everyone. 

i felt a little bit buried under the work that needs to be done and i had to force myself to do the work on the sex AI stuff but now that i got it working i think i feel more at ease which is good. there's feedback we got about making the swimming easier/more satisfying which i'm kind of ignoring right now because there's other things to be done but maybe also because it's not what i want to hear.

### 09/11/2024 - things

progress update: there is now dialogue in our game. we're using ink for it. i added a bunch of functionalities such as different text speeds, pauses inline pauses, and ambient dialogue that progresses automatically. when you sing near a character and harmonize, dialogue starts. i polished the look of the singing aura thing. we did our gateway presentation and i think it went well.

what's going on now: i'm working on the sprites for our main swimmer character. i'm also trying to design the look of Teacher. i'm about to start working on the npc AI for the sexual Main Act.

i feel excited about working on the npc AI because of the possibilities it yields in terms of making the sex feels more fluid and interesting. we started to realize that having a meter that goes up until sex is "accomplished" may not be the way to go and so i'm interested in finding out if doing things with the AI may offer a more interesting solution, maybe something like: the npc's behavior is influenced by the player's behavior. once the npc has gone throuh a few different cycles, which could take different amounts of time and go throuh different steps, the sex moves on to the next part. things can feel differently if they become very intense very fast or very mellow etc.

the other day winnie said an interesting remark on how our game may not be really about "swimming" so much so as about communication. i think i agree with the former part although i do still find it cool to call it the Swimming Game in a kind of tongue-in-cheek way. the latter part i have to think more about but it does seem to be a major thing in our story. i'm interested in thinking about different ways the singing/harmonizing mechanic can be recontextualized in ways that convey different communication ideas. a blocker in my mind right now is how do we explain to the player how to understand those different harmonizing subtleties without overtly-tutorializing, especially in the context of "the swimmer has lived in this world their entire life and doesn't need to learn about singing". i wonder if we could/should make singing another new outcome of evolution to make the tutorializing more organic?

yesterday we had a karaoke party with friends which was very fun. i did end up having to take care of two different friends for different reasons but i think i genuinely really enjoy helping my friends be okay so i don't think i minded very much (maybe i even preferred it to spending the entire night just singing/dancing. i dunno maybe i need that sort of human fulfillment to feel good about myself). i did feel annoyed that i had to go home much later than i planned to and had to go to my saturday class very sleepy this morning. but i think i much prefer having done that than the alternative where i just went home early and got my sleep but wasn't there for my friends. i'm not sure how this ties into thesis but it's what i'm thinking of right now. han said to me and in his diary that he feels like he doesn't want to share as much personal stuff here anymore for certain reasons that you can read on his. i feel similarly but i also feel bad because it was me that raised that fear/discomfort in the first place so i hope that we can find a healthy and still true and productive common ground so we can keep sharing things and feel ok about it.

### 24/10/2024 - sharing

![image](https://github.com/user-attachments/assets/dcf89847-aeba-45d2-be76-0429fb7dad07)

the singing area looks like this now.

![image](https://github.com/user-attachments/assets/174ad1eb-0ad8-42bf-a015-2363cc5da25a)

i made path nodes and gizmos. i've never made gizmos before! i am now the master of the gizmos.

![image](https://github.com/user-attachments/assets/1e8cebce-b21c-4c09-96ee-bd287fd9defc)

i've also been experimenting with a mini-game where you pursue your sex partner while singing with them.

can't think of much to write about right now. i feel myself running out of steam and i have this 3-week theater class starting tomorrow night that i'm afraid will take a lot of time away. after seeing that one of my classmates is using our thesis diaries for research and other reasons i decided that i've been sharing a bit too much here, so i moved some of my feelings to a different secret place. my mom told me though after watching my [wordhack talk](https://youtu.be/msAaymmVK-4?si=LTrh6pM3jrgGj6SH) probably that i should refrain from sharing so much about my life online (this is unrelated to why i'm choosing to share less here) and i am a rebellious son so i will continue to be as honest and real as possible. just maybe certain things don't need to be here.

### 17/10/2024

i gave a presentation today in thesis class about blurry storytelling. the slides with my notes are [over here](https://docs.google.com/presentation/d/1SbXJaU46ZtkqGyveD-ZywGkGmqK-IY4_GzHXLtd9RbI/edit?usp=sharing). i did some research for this and read a few chapters from this book of essays called beasts of the deep which gave me some inspiration but tbh the presentation ended up being more a synthesis of some random thoughts i put together than actual major research where i learn new useful things. which is okay? i enjoyed giving the presentation and i think people felt engaged.

this week i worked on implementing a singing system, it looks like this

![image](https://github.com/user-attachments/assets/a8d9bde2-6e36-4834-9a75-514e665e3959)

i did some research about scales and affect and i've thought a lot about how many notes we want to have and which ones. right not it's A, B, C#, D#, and G#, with the potential addition of E and F#. i'm not sure what scale anymore that is but i'm pretty sure it has a name. 5 seems to be a simple and good number in part because it's what OoT/MM does, but it would be nice to have more choice so we're not rly sure yet. the other thing is that we wanna have a system where you have to harmonize with NPCs to communicate/have sex with them, and we don't want that to be super complicated either. Han suggested today going with 7 notes and keeping the graphic of 5 sides to make it feel more simple than it is, but that feels a bit deceiving to me and i feel like it could muddy the waters. i dunno i guess i'll try with a 7-faced sprite and see what happens. it would also be cool if you can shift the notes a step or half one if you press certain keys (again like in OoT/MM). overall i think it's cool to have something creative additional while swimming around. han also suggested today the singing/sex minigame have you follow a character while swimming and singing at the same time which feels fun and exciting so i want to try that next. it would also be a good lead-up into experimenting with AI for the tangled organs sex part.

i've been thinking a bit about how the player knows what note the npcs are singing. i kind of wanted to make it just sound-based but that feels a bit cruel to the player, but i also didn't want to do something super obvious with colors like i did with [project orpheus](https://hatimb00.itch.io/orpheus) or how they do it in wandersong. right now we're doing this thing where a simplified translucent version of the wheel appears in front of the npc which i think looks not terrible.

i made [this playlist](https://youtube.com/playlist?list=PLuRSOFil61a2WchtsKyUBoZls3dSezctt&si=5Qya79s76ivdI6j9) to begin thinking about music and what we want our game to sound like. i invited han to it but i don't think he's had time to add anything yet.

i also worked a little bit on adding a kick when you swim near a wall or ground. it feels fun. han suggested moving the kick to a specific button instead of it being automatic which feels maybe too much for me, but this lead into us getting the idea that if you use the backstroke button for a quick kick and let go of the button quickly, then the camera/body shifts to look at the direction of the kick. right now the kick has a kinda ugly cloud animation which i think would look better if we use a vfx 3d effect.

next is the part where i talk about my feelings.

once again i've been feeling pretty overwhelmed (especially when introducing new mechanics like singing) thinking about how many things i want us to have for the end of the school year. i was telling my therapist the other day how much i wanted our project to be COMPLETE at the end and not one of those [chapter 1](https://hatimb00.itch.io/a-heros-passage) kind of things that we promise ourselves to keep working on afterwards but then just end up in indefinite limbo that i see so much with past graduating students (no ill intentions here -- i have a lot of respect for them and very much know that things get in the way.) but i think everything will be okay and we'll make lots of cool stuff. the other thing is that my ex (feels very weird to use that term) who i'm still in love with told me that he's read my thesis blog (this) which took me off-guard because i hadn't shared it with anyone outside of class (still thinking about how he found it -- someone's github profile feels like a weird space to look at). i guess i don't really mind it since this was always meant to be public but i did feel a bit embarrassed since i think i've written about him a couple times here. it made me rethink what i am and want to share here but i think i'll continue being as honest as possible so that's why i'm writing this here right now. part of me tbh also probably did want him to find it and read it tho altho i was never planning to send it to him or make any of that sort of attempt. i saw a cool show yesterday at this place where we saw each other a lot but i've been feeling very strange and sad everytime i've spent time there since he's been gone. this has also made me think about how i insisted that our game's story begins with a break up and that the protagonist has an ambivalent relationship with sex and how i feel like everything that i have been making these past few years has been so shamelessly about myself ([growth spurt](https://gamesformycomputer.itch.io/growth-spurt) and the whole crush thing too) which is kind of funny but it's gotta come from somewhere right. i think han also relates a lot to these things though and the sex stuff especially has felt more driven by his own experiences which is cool and i'm glad that we can put these things together.


### 12/10/2024 - thesis playtest
this is kind of a part 2 of the previous update but it felt more right to have it separate it's now 3 am and i think as a way of coping with my unstable feelings about thesis i worked for a while on trails and i think i feel better now because before trails annoyed me a lot and i couldn't get it to look right but now i feel i am the master of trails and everything will be ok.

![image](https://github.com/user-attachments/assets/65c3089d-1b1a-4f16-8a20-6b017626a9fe)

it's too bad they always look bad in still images

### 11/10/2024 - thesis playtest
we had those today. spyri, oyku, antonio, eric, lawra, mut, ethan, nichole and some other people that i didn't put in my notes played our game. it was a very overwhelming experience because people kept telling us very different things and suggesting different paths and a lot of those things sounded very interesting but also hard to do and some of these things sounded less good to me but also kept coming up.  i felt very drained by the end of class. i'm thinking back about what winnie told us a few days ago, that we shouldn't rly be playtesting our game at this point and that we should just have our head down deep in the sand. i think i kind of disagree because i do feel like there was a lot of things said today that i'm glad were said now rather than later when things might feel more solidified and less fluid but i also understand why she said it because it feels also very confusing and i was really looking forward to taking a break from working on these two prototypes and working on some new ones but now i feel like we have to continue working on these but maybe that's not the right move at all i dunno.

without looking at my notes, i think overall the big changes i want to do to the swimming (or am at least curious about):
1. think more about the design & scale of the space where the prototype takes place. swimming far and fast feels fun so space should also be big.
2. have particles floating around for feeling movement and also cool atmosphere.
3. having more/different swimming animations maybe depending on which buttons are pressed or speed
4. being able to roll around if camera points all the way down or up
5. trying sound out
6. kicking wall

i do think overall tho that people were getting the rhythm mechanic more though i think it could still be communicated better given that still no one could really reach my top speed. which maybe is ok maybe it just takes time to learn it. i'm starting to think how we can teach all this to people in the game. i guess i could still mess with camera stuff more though, maybe increase the panini or fisheye effect when striding forward. idk why i'm still struggling so much with adding particles to it. it just seems like it would look bad no matter how i approach it. i also had the idea of maybe me and han swapping prototypes for a week or two and seeing what happens.

the sex appendage looks a lot like a penis and we want it to look less so. there was talk about having a representation of the yonic and i guess that's interesting but also i feel like our sex organ right now isn't really that penisy? i dunno i feel like penises and traditional representations of sex is all about thrusting and entering things and i guess the thrusting is there okay but our thing is also like the knotting and the twisting around and i feel like that's not really something that has a heteronormative irl complement. i feel like representing something something more vagina-like would be cool but i feel like

1. it's not really something that speaks to my experience and i wouldn't know how to properly represent it
2. it's not something we're responsible for
3. having the two characters have the same/similar sex organ and us trying to make an organ that is neither (but definitely seems and looks and acts more penis-like) kind of goes beyond this sort of binary
4. we're going for a vision/representation of sex that isn't about penises or vaginas or nipples assholes or any specific organ for that matter but about the act and the rituality and the feelings themselves

but i dunno. han might feel differently i guess we haven't spoken much after class since we both were feeling pretty drained. uuuuuuuuh yeah

### 03/10/2024 - slug                            
hello
```
                            oo
                  __________||
           __,..="^  . , "  , \
_ _ _ _ _ <.__________________/
```
i feel stuck in a hell where the walls are made of faulty collision code and my tormentors are different people playing my swimming prototype and giving me very varied feedback and the fire is made of unity loading excruciatingly slowly on my thinkpad and the ground is made of all the different variables that i could change and the trials are not knowing which ones to change and this metaphor is running out of steam.

things are actually not that bad i think i just had to vent a little bit. i had a talk with both lee and antonio recently about their respective games and collision handling and read a bunch of physics stuff and it was very useful. i think people mostly like the prototype? i just added a new animation for "swimming forward slowly" which i think makes the difference between making the big initial stride and the coasting through more noticeable. it seems right to try to add more things to make that part feel more "juicy" and "feedbacky" but i'm not sure what that thing is. people have suggested bubbles but i don't think it would make very much sense to have bubbles in that context since the characters don't breathe and are very far from the surface. maybe a trail? could look weird with 2D sprites tho. a small screen shake? maybe they shed part of their body?

i made more sketches for our main character. i struggled a lot with drawing their face from the front and giving it that distinctive half-moon shape but i think i was kind of getting it towards the end (the last two i made are the last on the right).

![image](https://github.com/user-attachments/assets/5d44f532-a952-42cc-a94f-672d264753e4)

today han and i drew up what we want to have achieved by the end of this semester. besides establishing the overall story/art/writing/music direction we also want to make a few more sex game prototypes, polish the ones we have so far, and introduce a dialogue system. it suddenly feels like a lot especially when thinking about how we're already almost done with week 5. more and more i feel like there's so many things i want to do and work on and i feel time slipping away from me. i hung out with two different friends on evenings this week and both times i had the urge to cancel and go home to work on thesis or prototype studio. it feels unfair that there's so many things i want to do and so little time and resources to do it. yet i prevail!!!!

i don't want to get to the stage where i stop seeing people and making plans to always be working on stuff. it's very depressing. actually not really? i think it becomes really intoxicating to get to that point of the semester. but it doesn't seem like the healthy thing to do.

yesterday i met with some friends from undergrad. we talked a bit about feeling lonely and not fulfilled ever since graduating (this is relevant to thesis i promise because a lot of my art is informed by my loneliness). one of them posited that the reason we feel this way is (in addition to not being able to meet people that match our worldliness + shared experience of lacking a home/feeling of adriftness) (especially not with americans) that our undergrad set us up to expect an overblown version of friendship where we spend almost 24/7 of our time together and that it's unrealistic and also difficult to get to that level of closeness with adults now without the saadiyat campus/device/experiment. i idealize my time at nyuad a lot but i think it genuinely was the happiest part of my life. i recently started therapy again and i'm not sure if i like my therapist very much because i think he's too agreeable/trying to comfort me in a way that feels fake to me. the work of catching him up with everything going on in my head is also exhausting and doesn't feel very productive. when i imagine the characters in our game they live in this very small environment close to one another yet with their own individual lives and aspirations, and the story in my head is shaping up to be about all of the characters slowly leaving that place. why does our main character not want to leave/evolve? somehow this feels right to me. i often feel resisting to go along with anything that comes out of a group that i am part of/on the edges of, maybe out of contrarianism or wanting to be special or fear of commitment or not believing they actually want me around or any sort of combination. i guess there's some sort of a connection there. i don't feel super excited about our game when i think about it right now and i think i am stuck in the prison of every possibility every and the likeliness that there might be some other projects out there with more worth pursuing and that we are wasting our time trying to make swimming good. but i think it's probably not very useful to listen to those thoughts. this just has to be my masterpiece. but it doesn't. but it kind of feels like it should. but it doesn't have to be. it's cool!

this entry got very personal! and not a lot about thesis. i think that's okay.

### 26/09/2024 - thoughts about sex and the connection of sex and games

Sex is pretty weird. It's something that I feel like I can feel all sorts of way about. I can crave it, get disgusted by it, and feel neutral about it all in the same day. I feel like it's impossible for me to go on living normally and think about anything else if I go on when not having it in a while but it can completely leave my mind as soon as I do have it for the following week or so or if I get too busy with other things. It can be both the closest/most alienating possible way to interact with somebody and the ultimate breaking of boundaries/the ultimate boundary between two people. In my life, it has been rare (or probably never?) for me to have sex with someone I loved. At the same time, the most intimate romantic relationship I've had was a completely sexless one. It can happen completely differently and involve different actions and feelings depending on the person and the current conditions. It's something that most people experience semi-regularly and yet it is something that is difficult to speak about or imagine other people (my friends, my teachers, my parents) having. Sex is a way for me to stop thinking about sex. Sex is a way to raise my self-worth. Sometimes I start having sex with people that I don't consider very attractive because I'm out of options or because it feels odd to leave the situation. Sometimes the sex is surprisingly good despite what I just described. Even then, almost every time I have sex I want the person immediately out of my vicinity and I rarely want to see them again. Sex with very attractive people can be very disappointing. Sometimes sex feels like a chore. Sometimes it feels like the pursuit of it is the most important thing in the world. There are things that I consider to be sex that others may not. The array of things that may turn on the individual person is as wide-ranging as there are things in the world. There are things that I find myself enjoying when I previously thought I wouldn't and that I may struggle to recreate. Sometimes things that hurt a little bit at first can feel extremely good. 

Sex is similar to water in the way that they both deal in boundaries. Water puts a physical barrier between people. It muffles actions and sounds, makes things slower. It also provides a medium to flow towards one another. Water is often used to facilitate sex. Swimming, like sex, despite not being things that we do very often, can feel like the most natural thing in the world when we are doing it. They can also both feel alienating, exhausting, uncomfortable, and overall weird. Both involve thrusting. Both can feel extremely good. Both involve breath control; if you can control your breath better, you may be able to be underwater for longer periods of time and thus swim faster/more efficiently. Breath control in sex can help delay an orgasm and many people find pleasure in being choked. They can both be violent, but in a strange, alternative way that is different from everyday life violence. People enjoy the feeling of being "embraced" in both. Both are often done in little clothing. They are both related to reproduction (sex can be used to reproduce/fetuses are swimming while gestating). Sex can be done while swimming. 

Progress update: I have been working on a swimming prototype. This is what it looks like:

![image](https://github.com/user-attachments/assets/dceffad9-fda4-4f26-a59c-973990a02336)

The controls are based on _b.l.u.e._ (in terms of options to move around, a focus on ease of getting to a certain location thanks to swim backward/laterally/up and down buttons) and _super mario 64_ (in terms of accumulating momentum and having to press the swimming button periodically for big strokes to reach top speed). There's also been talk of incorporating the boost mode from _majora's mask 3D_. I'm trying to reach a balance between fun momentum, floatiness, tactileness, resistance, and being actually able to reach things without going insane. It's a difficult one to achieve. Right now the game feels really good to me but reactions from players have varied a lot. It's frustrating that the game can look very differently in other people's eyes and depending on how much they've played it. I'm thinking a lot about how much I want to incorporate everyone's feedback and how much I'm willing to compromise my own vision of feeling good. 

Right now the swimmer sprite is a placeholder but I really really really want us to have 3D models for our characters. Han has cast doubt on our ability to do this for every character with animations and everything, which is fair (especially when I'm not a 3D guy at all), but I think I feel really attached to the idea of 3D models out of a nostalgic(?) idea of what a "real" game should be and feel like and a certain vibe I have in mind. When working on [_Growth Spurt_](https://gamesformycomputer.itch.io/growth-spurt) I also felt constantly insecure from comparisons to _The Anthology of the Killer_ as I started to see my style more and more influenced by it so I guess this is also me trying to step further away from that and not be a copycat. People have been responding well to the sprite though despite it being a very rough draft and I guess it wouldn't be so bad if we keep going down that direction.

I'm currently struggling trying to deal with the physics/collisions going on with my swimmer. The Unity character controller is starting to give me issues as I realized that it never rotates/it always stays aligned with world-up. Given that and also rebounds from collisions feeling very exaggerated and out of control I've started to transition to a rigid body system, though I've also been thinking of making my own pseudo physics system (might ask the [_discone_](https://withpondlife.itch.io/discone) folks and/or Antonio for help). 

What else is going on? I've started to think about what might be out there in the water for players to interact with (algae, ring boosters, coral, etc.). I've also been thinking a lot about what our story might be like and the themes and I feel excited to flesh it out. More on this in the future.

Oh, and also made these sketches trying to get a feel for our main character:

![image](https://github.com/user-attachments/assets/dbdebc3a-f860-4eeb-9572-ebdf38906c3f)

I personally like number 2 from the left the most, but people have been reacting more positively to number 4, so we might go with that design. I'll make some sketch variations of both. We'll probably use the other ones for NPCs, though right now number 2 feels too main character to be in the world which makes me more inclined to have him be the protagonist (especially with the mask/evolution theme we have going on), but I should probably listen to what other people have to say.

This update was very long and took a while to write. I wonder if in the future this should become more pure diary than devlog. We'll see.

### 17/09/2024 - thoughts about swimming games

Over the past week, Han and I played a few different swimming games. Here's the result of our research:

![image](https://github.com/user-attachments/assets/73c91f64-01a3-44b1-98e0-cab66c814e47)

Some other games that we looked into but didn't make it to the board include: _Tomb Raider Underworld_, _Metal Gear Solid 2_, _Donkey Kong Country_, _Ecco: Defender of the Future_, _Majora's Mask_ (the 3DS version), and more. My personal favorites to play were _Ecco_, _b.l.u.e: Legend of Water_, and _Majora's Mask_. The controls in _b.l.u.e._ felt both fairly simple and intuitive, but also complex and different enough from regular ground movement that it felt underwater-y, but also somewhat boring in terms of resistance (or lack of) and tactile-ness. Ecco felt extremely dynamic and uninhibited in an exciting _Sonic The Hedgehog_-ish direction (but different from Sonic water levels, which suck), but also a bit stilted and limited. The swimming in _Majora's Mask_ isn't as well-developed as either of these two, but the boosting feels very fun, like a well-made 3D adaptation of the _Ecco_ boost (which looked very boring in the Ecco 3D gameplay footage we watched). 

It surprised me a how many of these games actually felt well-realized and fun to play, especially since I was going into this with the assumption of "swimming in games is never good". This felt a bit discouraging. I started to think that maybe a better more nuanced statement would be "swimming levels in games are almost never good; but some swimming games are good. they are just few and far between" (I was a bit surprised though by how fun swimming actually felt in _Super Mario 64_ (way more than I remembered)... but mostly just in terms of roaming feel, as my fun stopped once I tried to reach any object underwater which was extremely tedious). I guess another conclusion that seems clearer now is that swimming in games can feel good, but they tend to hit similar themes/gameplay elements: either a sort of very cozy exploration toy, horror, or action). The other thing is that even if certain games impressed me, it was still difficult for me to imagine spending more than maybe an hour playing it (but then again, I also don't want to spend more than around that amount of time in water in real life...) as it would tend to get too close to either side of the "fluid but boring" vs. "tactile but painful" spectrum. Our game might land somewhere in-between, but I'm also not sure exactly where or how. I hope this becomes clearer as we just get into prototype-making and experimenting this week. 

I'm realizing that the previous paragraph is somewhat messy and probably hard to read and get a clear picture of my ideas. I got the urge to try to rewrite it but I think it would be better to leave it as is for the sake of not making this part of my process (diary-writing) overly tedious and keep it honest.

Another thing that Han and I did today was talk about our experiences with sex and thoughts about it. I've had some ideas germinate in my head about the relationship between swimming/water and sex, and what I want our game to say about it. I'll try to share some of them in my next entry once they have cultivated some more.

### 10/09/2024 - going into thesis

After seeing [_discone_](https://withpondlife.itch.io/discone)'s wiki last year where the authors wrote diary entries pertaining but not just to the game's development, I felt inspired to do something similar (this is also a bit adjacent to my [_Game of Theseus_](https://hatimb00.itch.io/the-game-of-theseus)). I spoke to my partner, [Han](https://github.com/hatimbenhsain/haha-thesis-25/wiki/Han-Diary), about it and he seemed enthusiastic about it, so it seems that we are now also doing it as we undertake our own thesis journey. Exciting.

Why did I want to do this? I often find it very rewarding to learn about my favorite artists' creative process and personal lives and I would like to offer something similar to anyone who might come across our game. I appreciate the transparency of it. I also experience a sort of exhibitionist pleasure in putting my personal thoughts online for anyone to read. I've spoken a bit more about this on my secret thoughts page on [my website](https://hatimbenhsain.github.io/).
 
Han and I haven't spoken very much about this, so I wonder if he has his own secret reasons. In general and going forward I hope he doesn't do things just because I suggest them. This is a frequent worry I have in all of my collaborations; that my creative voice is too strong and that we end up mostly just doing what I suggest with some but not as much creative inputs from my partners. This may sound narcissistic or overly-self-centered (and I guess it probably is) but this is something that I've felt during almost all of my group projects at the Game Center. I always fear that it may build resentment amongst my teammates. I do genuinely think that I generally have cool ideas and that other people like them, but I want to get better at this for the sake of an ideal I have of creating a beautiful artifact where every individual voice comes together equally to make it beautiful. And also I guess to make people more comfortable around me. I think I still unfortunately struggle with a lack of trust in my collaborators, especially if I really care about the end goal. I hope that in the future I can find ways to achieve more balance in my collaborations.

We're making a game about **swimming**! This is both exciting and scary. Exciting because it feels like there's never been a game that makes it feel really good, and scary because it feels like there's never been a game that makes it feel really good. I don't think making a swimming game is the white whale/magnum opus that I've been pursuing my whole life, but it's something that feels new and enticing. We also want to make at least part of the game about either **sex or masturbation**, similarly because we're unsatisfied with the way they are usually depicted in games, but I'm not sure how it will fit into the game. I personally have wanted for a very long time to make something about sex, but every idea I get feels too dumb/cringe/self-indulgent/etc. or I shy away from exploring it for the sake of my image, so I'm excited to finally do it. The link between the two (swimming/sex) we haven't figured out yet, but I feel like there's _something_ there. Other things that feel important are **body horror**, transformation, **exploration**, tactileness, interesting encounters, **sincerity**, not taking itself too seriously.