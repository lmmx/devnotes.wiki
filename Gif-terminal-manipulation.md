> Old way to cut out every other frame (requires you manually find frame count):

> ```
> gifsicle input_file.gif `seq -f "#%g" 0 2 273` --unoptimize -O2 -o output_file.gif
> ```

Alternative, easier to put in bashrc ([via](http://unix.stackexchange.com/questions/89242/remove-nth-frames-of-a-gif-remove-a-frame-every-n-frames)), e.g. to halve frames (not necessarily half filesize):

    gif_framecount_reducer input.gif 2

appends `_reduced_x2` to filename

```sh
function gif_framecount_reducer () {
  # args: $gif_path $frames_reduction_factor
  local orig_gif="${1?'Missing GIF filename parameter'}"
  local reduction_factor=${2?'Missing reduction factor parameter'}
  # Extracting the delays between each frames
  local orig_delay=$(gifsicle -I "$orig_gif" | sed -ne 's/.*delay \([0-9.]\+\)s/\1/p' | uniq)
  # Ensuring this delay is constant
  [ $(echo "$orig_delay" | wc -l) -ne 1 ] \
    && echo "Input GIF doesn't have a fixed framerate" >&2 \
    && return 1
  # Computing the current and new FPS
  local new_fps=$(echo "(1/$orig_delay)/$reduction_factor" | bc)
  # Exploding the animation into individual images in /var/tmp
  local tmp_frames_prefix="/var/tmp/${orig_gif%.*}_"
  convert "$orig_gif" -coalesce +adjoin "$tmp_frames_prefix%05d.gif"
  local frames_count=$(ls "$tmp_frames_prefix"*.gif | wc -l)
  # Creating a symlink for one frame every $reduction_factor
  local sel_frames_prefix="/var/tmp/sel_${orig_gif%.*}_"
  for i in $(seq 0 $reduction_factor $((frames_count-1))); do
    local suffix=$(printf "%05d.gif" $i)
    ln -s "$tmp_frames_prefix$suffix" "$sel_frames_prefix$suffix"
  done
  # Assembling the new animated GIF from the selected frames
  convert -delay $new_fps "$sel_frames_prefix"*.gif "${orig_gif%.*}_reduced_x${reduction_factor}.gif"
  # Cleaning up
  rm "$tmp_frames_prefix"*.gif "$sel_frames_prefix"*.gif
}
```

Replace /usr/bin/gifsicle with new release (static binary) [via](https://pornel.net/lossygif) current GitHub release: [1.82.1](https://github.com/pornel/giflossy/releases/tag/lossy%2F1.82.1)

```sh
gifsicle -O3 --lossy=30 -o output.gif input_reduced_x2.gif
```

Unlike the hosted service at [ezgif.com/optimize](http://ezgif.com/optimize) (which is great!), can use any value for the `--lossy` flag.

```sh
function gifopt() {
	# args: $input_file ($loss_level)
	if [ -z "$2" ]
	then
		# use default of 30
		loss_level=30
	elif [[ "$2" =~ ^[0-9]+$ ]] && [ "$2" -ge 30 -a "$2" -le 200 ]
	then
		loss_level=$2
	else
		echo "${2:-"Loss level parameter must be an integer from 30-200"}" 1>&2
		exit 1
	fi
	local inputgif="${1?'Missing input file parameter'}"
	local gifname="$(basename $inputgif .gif)"
	basegifname=$(echo "$gifname" | sed 's/_reduced_x[0-9]//g')
	outputgif="$basegifname-opt.gif"
	gifsicle -O3 --lossy="$loss_level" -o "$outputgif" "$inputgif";
	local oldfilesize=$(du -h $inputgif | cut -f1)
	local newfilesize=$(du -h $outputgif | cut -f1)
	echo "File reduced from $oldfilesize to $newfilesize as $outputgif"
}
```

* related: [`ffcast`/`xrectsel` GIF screencast function](https://github.com/lmmx/devnotes/wiki/Bash-script:-screencast-GIF-(via-temp-.avi))