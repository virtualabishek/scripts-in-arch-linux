## Steps to do setup for android SDK in arch. I did from the AUR packages before but had some issues and came did the following one.

```bash
# 1. Make folders
mkdir -p ~/Android/Sdk/cmdline-tools

# 2. Download the official cmdline-tools
cd ~/Android/Sdk
curl -o commandlinetools.zip https://dl.google.com/android/repository/commandlinetools-linux-9477386_latest.zip

# 3. Extract them
unzip commandlinetools.zip -d cmdline-tools

# 4. Fix folder structure
mv cmdline-tools/cmdline-tools cmdline-tools/latest

# 5. Add to PATH (add these lines to ~/.bashrc so it's permanent)
echo 'export ANDROID_SDK_ROOT=~/Android/Sdk' >> ~/.bashrc
echo 'export ANDROID_HOME=$ANDROID_SDK_ROOT' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_SDK_ROOT/cmdline-tools/latest/bin:$ANDROID_SDK_ROOT/platform-tools' >> ~/.bashrc

# 6. Apply changes now
source ~/.bashrc

# 7. Test
sdkmanager --list
```
