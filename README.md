# How does an NVIDIA RTX 5090 actually work?

This explorable was made for Hack Club. It explains how an NVIDIA RTX 5090 functions 
and its real life use cases in an interactive way.

**Play it:** https://arjun-pai.github.io/How-does-your-NVIDIA-RTX-5090-actually-work/


<img width="1366" height="521" alt="image" src="https://github.com/user-attachments/assets/c4a4579a-8950-44bf-b982-75ccc8cc7b5c" />


## What you can try

- **Chip map:** It shows you the diagram of the RTX 5090 and you can hover over it.
- **Cores:** Same as the chip map but instead a diagram of an SM.
- **Ray tracing:** Shows a live demo of a ball and a lamp and you can control where the lamp goes.
- **Frame Generation:** Shows how a video looks so smooth by showing invented frames.
- **Tile demo:** Move the slider to switch on more SMs and watch the picture finish sooner.
- **CPU vs GPU race:** Guess who wins each job, then watch them race.
- **Ray hunt:** Aim a ray and guess whether it hits the triangle.
- **Spot the fake:** Pick the ball that has invented frames.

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
and how to write it and it also spotted my obivious mistakes like how the frames was 5 and not 3 as i did before and helped with syntax errors. 
It wrote about 15% as it wrote the code for the white line in the frame generation and more.
It also helped me in formatting the entire code and organizing the entire thing. 
Also after i added the games some of the games and the memory didnt work so i asked ai to help me fix it.



![Hackatime](https://hackatime.hackclub.com/api/v1/badge/U0CBQLFH5H6/project/How%20does%20a%20NVIDIA%20RTX%205090%20actually%20work)

