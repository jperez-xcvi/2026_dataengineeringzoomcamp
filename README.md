# 2026_dataengineeringzoomcamp
Repository to submit requirements for Data Engineering Zoompcamp 2026

# Solution for homework #1
## Question 1. Understanding Docker images
Run docker with the `python:3.13` image. Use an entrypoint `bash` to interact with the container.

What's the version of pip in the image?

- 25.3
- 24.3.1
- 24.2.1
- 23.3.1

### Solution
bash input
```
docker run -it --entrypoint bash python:3.13
pip --version
```

bash output
```
pip 25.3 from /usr/local/lib/python3.13/site-packages/pip (python 3.13)
```
