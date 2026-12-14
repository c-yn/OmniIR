<h1 align="center">OmniIR: A Bio-Inspired Network for Efficient Universal Image Restoration
</h1>

:star: If OmniIR is helpful for you, please help cite our paper and star this repo. Thanks! :hugs:

## <a name="update"></a>:new: News

- **2026.12.14**: :fire: This repo is released
🎄 Merry Christmas! and Happy New Year!

## <a name="setup"></a> ⚙️ Setup

See [INSTALL.md](INSTALL.md) for the installation of dependencies required to run OmniIR.


## <a name="training"></a> :wrench: Training and Evaluation

Training and Testing instructions for single-degradation&composite degradation and all-in-one tasks are provided in Single_Composite and All_in_One directories, respectively.

|Tasks|Instructions|Visual Results|Pre-trained Models|Datasets|
|---|---|---|---|---|
|Single and composite degradation|<h6 align="center">[Link](./Single_Composite/README.md)</h6>|<h6 align="center">[百度网盘](https://pan.baidu.com/s/1xORC2vued4OO9pWGv64etg?pwd=7fgr)</h6>|<h6 align="center">[Google Drive](https://drive.google.com/drive/folders/1AtB0lMCeU0DUsp8MVt8e5RoW76exdi0v?usp=sharing), [百度网盘](https://pan.baidu.com/s/1HPSISErzfcaVpRyPIijA_Q?pwd=j9pj)</h6>|<h6 align="center">Desnowing ([Google Drive](https://drive.google.com/drive/folders/1-KVJEk25jV3Ds4AG0QJwB8VKYx9GgNGV?usp=sharing), [百度网盘](https://pan.baidu.com/s/1AhijfTRP8ECdmR_UiqoO_Q?pwd=a5pz)). Dehazing ([Google Drive](https://drive.google.com/drive/folders/1-Jc7IujbGtfVLuUISZUcRWD1L5prsNqT?usp=sharing), [百度网盘](https://pan.baidu.com/s/1yTDmn6SfGtyQJE6-7V8WlA?pwd=sxdb)). CDD([百度网盘](https://pan.baidu.com/s/1ywdstQ8iN0Solb2Srx-PKw?pwd=sbqi)). LOLBlur ([百度网盘](https://pan.baidu.com/s/1LFrpLu-8oDOsMQ972ixIWw?pwd=dfte))|
|All-in-one|<h6 align="center">[Link](./All_in_One/README.md)</h6>|<h6 align="center">[百度网盘](https://pan.baidu.com/s/1xORC2vued4OO9pWGv64etg?pwd=7fgr)</h6>|<h6 align="center">[Google Drive](https://drive.google.com/drive/folders/1AtB0lMCeU0DUsp8MVt8e5RoW76exdi0v?usp=sharing), [百度网盘](https://pan.baidu.com/s/1HPSISErzfcaVpRyPIijA_Q?pwd=j9pj)</h6>|<h6 align="center">[百度网盘](https://pan.baidu.com/s/1Ld3UGn_q9cBjrTwfjYlA9w?pwd=vbjv)|

## <a name="inference"></a> 💫 Demo
(For all-in-one demo, please refer to [demo.py](All_in_One/demo.py).)
To test the pre-trained OmniIR models on your own images, you can download the models, place them in ```pretrain_model```.

Example: use the model pretrained on CDD on your own images:
```
python demo.py --input_dir './demo/degraded/' --result_dir './demo/restored/' --dataset CDD
```
```
python demo.py --input_dir './demo/degraded/1.png' --result_dir './demo/restored/' --dataset CDD
```

## :notebook: Citation

Please cite us if our work is useful for your research.

```
@article{omniir,
  title={OmniIR: A Bio-Inspired Network for Efficient Universal Image Restoration},
  author={Cui, Yuning and Ren, Wenqi and Shi, Boxin and Yang, Ming-Hsuan and Knoll, Alois},
  journal={IEEE Transactions on Pattern Analysis and Machine Intelligence},
  year={2026}
}

```

## :envelope: Contact

Should you have any question, please contact cuiyuning16@gmail.com
