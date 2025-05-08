**Welcome to the DL-Art-School wiki!**

# Self-supervised speech model
## Best-RQ model
### pre pretraining
config:  
dataset: librilight.  
arch: streaming model with looking ahead 240ms.  
train: 30k step.  
![image](https://github.com/user-attachments/assets/e599fdbe-b348-4d09-ba02-e0124b33fdfd)
### pretraining with more dataset
TBC
# LLM with speech
## ASR
### Best-RQ LLM(QWen1.5B-Instruct) pre-align
![image](https://github.com/user-attachments/assets/688e5675-20a6-4c2d-9027-4c169b5fd7cf)
![image](https://github.com/user-attachments/assets/cb8603d7-0397-4544-975a-86f44e4f2c3b)
update
![image](https://github.com/user-attachments/assets/250b88ab-3836-4575-b85e-50be3f2ef89c)
![image](https://github.com/user-attachments/assets/f7970838-acf8-4f5a-ba8b-e1b8318ac353)

### Best-RQ LLM(QWen1.5B-Instruct)
![image](https://github.com/user-attachments/assets/9746229c-2636-4261-b1a3-7229d6bb4feb)
![image](https://github.com/user-attachments/assets/e43d0b27-f52b-4b39-9f1b-99633d18ede6)
![image](https://github.com/user-attachments/assets/c7ebf638-a5c7-4244-a79b-f2dbcd90ff09)


dataset|librispeech-clean|librispeech-other|
|-------|-------|-------|
wer|6.7%|16.3%|

