# Use builder in actions for linux

## Basic usage

Add steps like below at your workflows

```yaml
      - name: Build micro use action
        uses: longyan/phpmicro-builder@master
        with:
          # if "ghrel" type source used, you need github token as input "githubtoken"
          githubtoken: ${{ secrets.GITHUB_TOKEN }}
          # comma splited extensions to enable
          exts: swoole
          # args used in make.sh, see wiki page "make.sh reference"
          args: -ext,bz2
          # build workdir, micro will be generated here as micro.sfx
          # dependencies sources will be downloaded here
          workdir: ${{ github.workspace }}/microbuild
      # you may want add cache here to build micro once
      # then we generate a phar for our project
      - name: Build my awesome php project
        shell: php {0}
        run: |
          <?php
          $pwd = "${{ github.workspace }}";
          $phar = new Phar("/tmp/myproject.phar");
          $phar->startBuffering();
          $phar->buildFromDirectory($pwd);
          $stub = "#!/usr/bin/php \n" . $phar->createDefaultStub('init.php','myapp/myapp.php');
          $phar->setStub($stub);
          $phar->stopBuffering();
          $phar->compressFiles(Phar::GZ);
      # pack up with micro
      - name: Pack up
        shell: bash
        run: |
          cat ${{ github.workspace }}/microbuild/micro.sfx /tmp/myproject.phar > ${{ github.workspace }}/myawesomeproj &&
          chmod 0755 ${{ github.workspace }}/myawesomeproj
```

## Action inputs and outputs

see {Action reference}(Action-reference) page

## Use a cache

TODO: fill this
