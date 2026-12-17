Add-Type -AssemblyName System.Windows.Forms;
$Mouse = Add-Type -MemberDefinition '[DllImport("user32.dll")] public static extern bool SetCursorPos(int X, int Y); [DllImport("user32.dll")] public static extern void mouse_event(uint dwFlags, uint dx, uint dy, uint dwData, UIntPtr dwExtraInfo);' -Name "Win32Mouse" -Namespace "Win32" -PassThru;

Write-Host "5 second mein aapka mouse jahan hoga, wahi jagah lock ho jayegi...";
Start-Sleep -Seconds 5;

$pos = [System.Windows.Forms.Cursor]::Position;
$X = $pos.X;
$Y = $pos.Y;
Write-Host "Locked at ($X, $Y). Har 1 second mein click shuru! Rokne ke liye Ctrl + C dabayein.";

while ($true) {
    $Mouse::SetCursorPos($X, $Y) | Out-Null;
    $Mouse::mouse_event(0x0002, $X, $Y, 0, [UIntPtr]::Zero);
    Start-Sleep -Milliseconds 50;
    $Mouse::mouse_event(0x0004, $X, $Y, 0, [UIntPtr]::Zero);
    Start-Sleep -Seconds 1;
}
https://docs.google.com/document/d/1uLb1WEUneM1tOSSMdG7oa8-unS4LNIyaE5oaLuSTyLc/edit?usp=drivesdk



