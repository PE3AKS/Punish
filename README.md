# PunishTools

A comprehensive punishment and anti-cheat system for Paper 1.21 Minecraft servers.

## Features

###  Punishment System
- **Ban** - Permanently or temporarily ban players
- **IP Ban** - Ban players by IP address
- **Mute** - Temporarily silence players
- **Kick** - Remove players from the server
- **Warn** - Issue warnings to players
- **Freeze** - Lock players in place for screening (auto-ban on logout)
- **Complete Punishment History** - Track all punishments per player

###  Integrated Anti-Cheat
- **Movement Checks**: Speed, Fly, NoFall detection
- **Combat Checks**: KillAura, Reach, Criticals, AutoClicker
- **Interaction Checks**: FastBreak, FastPlace, Scaffold
- **Automatic Flagging**: Players are flagged and tracked
- **Auto-Punishment**: Configurable thresholds for automatic kicks/bans
- **Staff Notifications**: Real-time alerts for suspicious behavior

###  Suspicious Player Tracking
- View all flagged players with `/sus`
- Detailed violation breakdowns per player
- Recent flag history with timestamps
- Click-to-punish interface for staff

## Commands

### Punishment Commands
```
/punish ban <player> <time|perm> <reason>
/punish tempban <player> <time> <reason>
/punish ipban <player> <time> <reason>
/punish mute <player> <time> <reason>
/punish kick <player> <reason>
/punish warn <player> <reason>
/punish freeze <player>
/punish unfreeze <player>

/unban <player> [reason]
/unmute <player> [reason]

/punishhistory <player> [page]
```

### Anti-Cheat Commands
```
/sus [player] - View suspicious players
/acconfig list - List all anti-cheat checks
/acconfig enable <check> - Enable a check
/acconfig disable <check> - Disable a check
/acconfig setthreshold <check> <amount> - Set violation threshold
/acconfig clearflags <player> - Clear player's flags
```

### Time Format
- `30m` = 30 minutes
- `2h` = 2 hours
- `1d` = 1 day
- `1w` = 1 week
- `perm` = permanent

## Permissions

```yaml
punishtools.* - All permissions

punishtools.punish - Use punishment commands
punishtools.punish.ban - Ban players
punishtools.punish.tempban - Temporarily ban players
punishtools.punish.ipban - IP ban players
punishtools.punish.mute - Mute players
punishtools.punish.kick - Kick players
punishtools.punish.warn - Warn players
punishtools.punish.freeze - Freeze players

punishtools.unban - Unban players
punishtools.unmute - Unmute players
punishtools.history - View punishment history
punishtools.sus - View suspicious players
punishtools.acconfig - Configure anti-cheat
punishtools.bypass - Bypass anti-cheat checks
punishtools.notify - Receive staff notifications
```

## Installation

1. Download the latest PunishTools.jar
2. Place it in your server's `plugins` folder
3. Restart your server
4. Configure settings in `plugins/PunishTools/config.yml`
5. Set up permissions for your staff

## Anti-Cheat Checks

The plugin includes comprehensive detection for:

- **Speed** - Detects players moving faster than allowed
- **Fly** - Catches unauthorized flight
- **NoFall** - Detects fall damage negation
- **KillAura** - Multi-target attack detection
- **Reach** - Extended attack range detection
- **Criticals** - Fake critical hit detection
- **AutoClicker** - Inhuman click speeds
- **FastBreak** - Instant block breaking
- **FastPlace** - Rapid block placement
- **Scaffold** - Automated bridging

## Configuration

Edit `config.yml` to customize:
- Anti-cheat sensitivity
- Auto-punishment thresholds
- Staff notifications
- Default punishment durations
- Data cleanup schedules

## Building from Source

Requirements:
- Java 21
- Maven 3.8+

```bash
git clone https://github.com/HENNI1S/PunishTools.git
cd PunishTools
mvn clean package
```

The compiled jar will be in `target/PunishTools-1.0.0.jar`

## Support

For issues, suggestions, or contributions:
- GitHub: https://github.com/PE3AKS/Punish
- Report bugs via GitHub Issues

## License

This project is licensed under the MIT License.

## Credits

Developed by HENNI1S for Paper 1.21 servers.

---

**Note**: This plugin requires Paper 1.21+. It will not work on Spigot or older Minecraft versions.
