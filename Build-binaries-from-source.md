```
#!/bin/bash

# run as administrator for go build to function properly!

version=2022-05-14
archs=(amd64 arm64 armhf)

# --insecure necessary because of expired certificate
curl --insecure https://codeberg.org/librarian/librarian/archive/$version.tar.gz > librarian.tar.gz
tar -zxf librarian.tar.gz
touch checksums.txt

for arch in ${archs[@]}; do
	cp -R librarian librarian_$arch
	cd librarian_$arch
    
	echo "Building $arch binary..."
	if [ $arch = armhf ]
	then
		CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -ldflags='-s -w'
	else
		CGO_ENABLED=0 GOOS=linux GOARCH=$arch go build -ldflags='-s -w'
	fi
	cd ..
	echo "Compacting $arch folder and generating shasum..."
	tar -czf librarian_${version}_${arch}.tar.gz librarian_$arch
	shasum -a 256 librarian_${version}_${arch}.tar.gz >> checksums.txt
	rm -rf librarian_${arch}
	echo "Done with $arch!"
done

rm -rf librarian librarian.tar.gz
echo
echo "Done all the tarballs!"
```
