# How does an NVIDIA RTX 5090 actually work?

This explorable was made for hackclub. It explains how an NVIDIA RTX 5090 functions 
and its real life use cases in an interactive way.

**Play it:** https://arjun-pai.github.io/How-does-your-NVIDIA-RTX-5090-actually-work/


<img width="1366" height="521" alt="image" src="https://github.com/user-attachments/assets/c4a4579a-8950-44bf-b982-75ccc8cc7b5c" />


## What you can try

- **Chip map:** It shows you the diagram of the rtx 5090 and you can hover over it.
- **Cores:** Same as the chip map but instead a diagram of an sm.
- **Ray tracing:** Shows a live demo of how your favourite game renders.
- **Frame Generation:** Shows how a video looks like a video.

## Why I made it

I always wondered how does a GPU make playing games and running AI so efficient and smooth?  

## What is simplified

The chip map is a drawing, not to scale, and which squares are grey is just for show.
In the tile demo, each SM does one tile at a time, but real ones juggle much more work.
The ray demo smooths noise with a basic blur, while the real card can use AI.
The frame demo puts dots halfway or evenly between real ones, but the card uses an AI model to make whole images.

## Built with

HTML, CSS and JavaScript in one file, with no libraries.

## Run it yourself

Download the repo and open `index.html` in a browser.

## AI use

AI helped me with writing NOT WROTE IT but helped me with how it needs to work 
and how to write it and it also spot our obivious mistakes like how the frames was 5 and not 3 as i did before and helped with syntax errors. 
It wrote about 5% as it wrote the code for the white line in the frame generation and more.
