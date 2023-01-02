Welcome to the mvtsbuilder wiki!

Documenting essential command lines to build and release each new version of the package.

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
`python3.9 -m pip install --index-url https://test.pypi.org/simple/ mvtsbuilder` <br>
`(joy)... $conda activate joy` <br>
`(joy)... $conda install ipykernel` <br>
`(joy)... $ipython kernel install --user --name=joy` <br>





