{
  session: {
    user: {
      id,
      username,
      email
    }
  },
  pins: {
    [pinId]: {
      id,
      userId,
      title,
      imageUrl,
      description,
      createdAt
    }
  },
  boards: {
    [boardId]: {
      id,
      userId,
      title,
      pinIds: []
    }
  },
  comments: {
    [commentId]: {
      id,
      userId,
      pinId,
      body,
      createdAt
    }
  },
  favorites: {
    [pinId]: true
  }
}
