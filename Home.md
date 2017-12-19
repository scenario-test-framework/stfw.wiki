# 暫定動作確認（配布アーカイブ用意前）

```
# clone
cd /tmp
git clone https://github.com/scenario-test-framework/stfw.git

# install
cd stfw/src/bin
./install

# PATHを通す
ln -s /usr/local/bin/stfw $(pwd)/stfw
stfw --help

# stfw project作成
mkdir /tmp/proj
cd /tmp/proj
stfw init
cd scenario/sample

# digdag local modeで動作確認
path_digdag=/path/to/clone/src/modules/digdag
${path_digdag} run scenario.dig --rerun -p stfw_scenario_dir="$(pwd)”

# digdag server起動
stfw server —help
stfw server start
# http://localhost:65432

# digdag push
${path_digdag} push sample -r 1.0.0

# digdag server modeで動作確認
${path_digdag} start sample scenario --session now -p stfw_scenario_dir="$(pwd)"
# http://localhost:65432/attempts/1

# server停止
stfw server stop

# PATHから外す
rm /usr/local/bin/stfw

```
