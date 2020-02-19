# Private ROS repository notes

## hack rosdep

    echo "yaml https://raw.githubusercontent.com/phil-marble/rosdistro/master/rosdep/base.yaml" \
        | sudo tee /etc/ros/rosdep/sources.list.d/99-phil-marble.list
    rosdep update

## Prepare upstream repo for a release

    catkin_generate_changelog [ --all ]
    vi CHANGELOG.rst package.xml # bump versions
    git add -p CHANGELOG.rst package.xml
    git commit -m 'Update changelog and bump versions'
    git tag -sa 1.1.0

## Create a new release repo

    $ mkdir ~/testbot-release && cd ~/testbot-release
    $ git init
    $ touch README && git add README
    $ git commit -m initial\ commit

## Release package for ubuntu

    name=testbot
    version=1.1.0

    $ bloom-export-upstream git@github.com:phil-marble/${name}.git \
        git --tag ${version} --output-dir /tmp --name=${name}
    $ cd ~/${name}-release
    $ git-bloom-import-upstream /tmp/${name}-${version}.tar.gz '' \
        --release-version ${version} --replace
    $ git-bloom-generate -y rosrelease melodic --source upstream -i 1
    $ git-bloom-generate -y rosdebian --prefix release/melodic \
        melodic -i 1 --os-name ubuntu
    $ git push -u origin upstream; \
        git push -u origin patches/release/melodic/${name}; \
        git push -u origin release/melodic/${name}; \
        git push -u origin patches/debian/melodic/${name}; \
        git push -u origin debian/melodic/${name}; \
        git push -u origin patches/debian/melodic/bionic/${name}; \
        git push -u origin debian/melodic/bionic/${name}; \
        git push origin upstream/${version}; \
        git push origin release/melodic/${name}/${version}-1; \
        git push origin debian/ros-melodic-${name}_${version}-1_bionic

## Build the package

    $ git checkout debian/melodic/bionic/${name}
    $ gbp buildpackage -rfakeroot -us -uc --git-ignore-branch
