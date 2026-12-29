# DERP: the Data Exhumation and Reconstitution Project

Software dies, and takes people's work with it. The company folds, the program stops running, and what's left is a folder of files that nothing will open.

We dig them up: work out how a format is put together, get the data out, and put it into something you can use today. When something can't be saved, we'd rather say so than guess quietly.

## Releases thus far:

### Get your video back
**[ave2mp4](https://github.com/derp-project/ave2mp4)** turns Avigilon `.ave` security-camera exports into ordinary MP4 files, without Windows or the vendor's player. Nothing is uploaded. It also tells you what was missing or damaged, because with footage that matters, a file that plays isn't always a file that's complete.

### Dig something up
**[vizbin](https://github.com/scottvr/vizbin)** is where a dig starts. It draws any file as a picture, so that records, tables and hidden structure show up by eye, then helps you test what you think you're seeing. It's one `pip install vizbin`, with no other dependencies.

To see a whole job from start to finish, read how it [recovers songs from a retired sequencer](https://github.com/scottvr/vizbin/blob/main/docs/CASE-STUDY.md) (a made-up one, built for the lesson) or [gets the video out of a security-camera export](https://github.com/scottvr/vizbin/blob/main/docs/CASE-STUDY-VIDEO.md).

We're also working on turning what a dig finds into full conversions. That isn't ready to show yet.

#### Got a dead format?
If you still have the program that made it, keep it. Two saves that differ by one small change, such as an empty project and the same project with one track, can tell you more than a hundred finished files. More to come.

### Dig something up for fun
**[QUARREL](https://derp-project.github.io/QUARREL/)** is Core War, played by mail\*. A 1984 game about programs that fight each other in memory, in a language whose last standard was never ratified, working in your browser<sup>1</sup>, serverless<sup>2</sup>, with full competitive arena<sup>3</sup>. 

[1] You don't *have* to use a browser.  
[2] Well, they aren't *our* servers.  
[3] Write a warrior, send it in as a GitHub issue, and GitHub Actions referees.  

[Source and rules and full explanations for all the asterisks](https://github.com/derp-project/QUARREL).

### From the tool shed
**[colab-jobs](https://github.com/derp-project/colab-jobs)** runs batch jobs on Google Colab GPUs from a laptop, stops the session when the job ends, and keeps a record of what each one cost.
