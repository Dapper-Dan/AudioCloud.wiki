```javascript

{
  entities: { 
    users: {
      1: {
        id: 1,
        displayName: 'Metallica',
        email: 'IloveSF81@aol.com',
        fullName: 'Lars U',
        profileImageUrl: 'photobucket.com/photos/graveyard.jpeg',
        uploadedSongIds: [11, 7]
      }, 
      2: {
        id: 2,
        displayName: 'stevie_nicks',
        email: 'immagypsy23@yahoo.com',
        fullName: 'Stevie Nicks',
        uploadedSongIds: [10]
      },
      3: {
        id: 3,
        displayName: 'anon02102020',
        email: 'iPOSTmusicThatsNotmine@netscape.net',
        fullName: 'John Doe',
        profileImageUrl: 'photobucket.com/photos/trollsmiling.gif',
        uploadedSongIds: [23]
      }  
    },
    tracks: {
      10: {
        id: 10,
        title: 'Edge of Seventeen',
        albumArtUrl: 'photobucket.com/photos/blondegirl.jpeg',
        tags: ['classic', 'mellow'],
        genre: 'Rock',
        description: 'Classic rock song by lead singer of Fleetwood Mac',
        trackUrl: 'darkcloud.com/stevienicks/edge17',
        artistId: 2
      },
      11: {
        id: 11,
        title: 'Enter Sandman',
        albumArtUrl: 'photobucket.com/photos/skullinfog.jpeg',
        tags: ['headbanger', 'metal', 'classic metal'],
        genre: 'Metal',
        description: "A classic metal track from the Bay Area's own, Metallica",
        trackUrl: 'darkcloud.com/metallica/sandman',
        artistId: 1
      },
      7: {
        id: 7,
        title: 'Master of Puppets',
        albumArtUrl: 'photobucket.com/photos/gravestones.jpeg',
        tags: ['metal', 'best guitar riffs'],
        genre: 'Metal',
        description: "A single off the album of the same name, Master of Puppets",
        trackUrl: 'darkcloud.com/metallica/puppetmaster',
        artistId: 1
      },
      23: {
        id: 23,
        title: 'Deadmau5 - The Reward is Cheese',
        tags: ['raaaager'],
        genre: 'EDM',
        trackUrl: 'darkcloud.com/anon02102020/deadmouse5-cheese',
        artistId: 3
      }
    }
  }
}
