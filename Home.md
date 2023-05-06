Welcome to the mvtsbuilder wiki!

Documenting essential command lines to build and release each new version of the package.
`$ cd Docum.../mvtsbuilder` <br/>
`$ conda activate mvtsbuidler` <br/>
`$ git add .` <br/>
`$ git commit -m "fix/feat: ...."`<br>
`$ semantic-release version`<br>
`$ git tag --list` <br>
`$ ~/.local/bin/poetry install`<br>
`$ cd docs`<br>
`$ make clean html` <br>
`$ git push` <br>
`$ git push --tags` <br>
`$ ~/.local/bin/poetry build` <br>
`$ ~/.local/bin/poetry config repositories.test-pypi https://test.pypi.org/legacy/` <br>
`$ ~/.local/bin/poetry publish -r test-pypi -u JiaxingQiu -p Q********3` <br>



Pitt: <br>
`$conda update --all` <br/>
`$conda create --name <your-env-name> python=3.9 -y`<br>
`$conda activate <your-env-name>` <br> 
`$python3.9 -m pip install --index-url https://test.pypi.org/simple/ mvtsbuilder` <br>
`(joy)... $conda activate joy` <br>
`(joy)... $conda install ipykernel` <br>
`(joy)... $ipython kernel install --user --name=joy` <br>
`(joy)... $python3.9` <br>
`>>> import pandas as pd` <br>
`>>> import mvtsbuilder` <br>
`>>> df = pd.read_csv("...sepsis_clean.csv")` <br>
`>>> prj = mvtsbuilder.Project("/ihome/mladi/qiuj/case_pitt")` <br>
`>>> prj.def_episode(4*24*60, 3*24*60, 60, 0, 7*24*60)` <br>
`>>> prj.build_mvts(source=df, frac=1, replace=False)` <br>
`>>> prj.mvts_df.to_csv("...)` <br>





