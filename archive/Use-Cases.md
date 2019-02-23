* Parallel directory walk
* Parallel remove
* Parallel copy
* Parallel tar/zip
* Parallel archive (copy from file system to storage and back)
* Parallel grep
* Parallel cmp/diff
* Ability to cache results for input to other commands
* Identify files older than specified date for purge
* List amount of storage consumed by users or subdirs
* Filter and sort files/directories by name, regex, type, date, size, etc
* Diff between two cached walks

Common rsync use cases:
* rsync -av --progress -h --log-file=/gpfs/gpfs0/rsynclogs/test.log /gpfs/gpfs0/projects/test /gpfs/gpfs0/projects2
* rsync -avzSH --delete --filter="- mustapha" hs5-data.ether:/gpfs/home/m* /intrepid_home >> /local/rsync/i_home_m
* rsync -avzSH --delete --whole-file hs1-data.ether:/gpfs/home/a* /intrepid_home >> /local/rsync/i_home_a
* I think we found later that compression ('z') usually doesn't help. So we mostly don't use it.